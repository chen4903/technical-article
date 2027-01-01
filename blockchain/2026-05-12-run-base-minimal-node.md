---
 layout: post
 category: blockchain
---

# 1. 我目前的状况

- ETH L1 已运行：

  - Reth（Execution）

  - Lighthouse（Consensus）

- JWT

```
/secrets/jwt.hex
```

# 2. 我的ETH L1运行情况

按照此[教程](https://github.com/chen4903/technical-article/blob/main/blockchain/2026-01-10-run-reth-full-and-archive-node.md)，我已经同步好了，节点运行正常。

- 执行客户端

```bash
reth node \
  --full \
  --chain mainnet \
  --datadir /root/code/node/eth/data \
  --http \
  --http.addr 0.0.0.0 \
  --http.port 7001 \
  --http.api "eth,net,web3,txpool,debug,trace" \
  --http.corsdomain "*" \
  --authrpc.jwtsecret /secrets/jwt.hex \
  --authrpc.addr 127.0.0.1 \
  --authrpc.port 8551 \
  --ws \
  --ws.addr 0.0.0.0 \
  --ws.port 7002 \
  --ws.api "eth,net,web3,txpool,debug,trace" \
  --ws.origins "*" \
  --ipcpath /root/code/node/eth/data/reth.ipc
```

- 共识客户端

```bash
lighthouse bn \
  --network mainnet \
  --execution-endpoint http://localhost:8551 \
  --execution-jwt /secrets/jwt.hex \
  --checkpoint-sync-url https://mainnet-checkpoint-sync.stakely.io \
  --disable-backfill-rate-limiting \
  --http \
  --http-address 0.0.0.0 \
  --http-port 5052
```

# 3. 克隆仓库并升级到最新正式版（关键）

> 官方 `base/node` 仓库里 `versions.env` 默认写死的 `v1.2.0` 已经过时，会导致：
> 1. `base-reth-node download` 请求模块化快照分片时丢掉 `static_files/` 前缀，全报 `404`；
> 2. 启动后无法与主网 peer 正常握手，一直卡在 `connected_peers: 0`。

进入目录并克隆 `base/node`：

```bash
mkdir -p /storage/node/base
cd /storage/node/base
git clone https://github.com/base/node.git
cd node
mkdir -p reth-data
```

将 `versions.env` 升级到最新正式版（以 `v1.7.0` 为例，最新版本号和 commit hash 可在 [base/base releases](https://github.com/base/base/releases) 查询）：

```bash
sed -i 's/BASE_RETH_NODE_TAG=.*/BASE_RETH_NODE_TAG=v1.7.0/' versions.env
sed -i 's/BASE_RETH_NODE_COMMIT=.*/BASE_RETH_NODE_COMMIT=055862848373857d71fb58134c47ded7cc87fb9d/' versions.env
cat versions.env
```

`v1.7.0` 移除了旧参数 `--rollup.disable-tx-pool-gossip`，提前删掉 `execution-entrypoint` 中的该行（稍后在 `docker-compose.yml` 里以只读卷挂载覆盖即可）：

```bash
sed -i '/--rollup.disable-tx-pool-gossip/d' execution-entrypoint
```

# 4. 下载 Reth V2 模块化快照（Minimal）

> Base 已切换为 Reth V2 模块化快照（参考 [chain.base.org/snapshots](https://chain.base.org/snapshots)）。
> 如果只需要查询最新状态、`eth_getLogs` 和最新交易 hash，选 **Minimal** 最省空间：
> - `state`（压缩包约 668 GiB，解压后 `db/mdbx.dat` 约 1.1 TB）
> - `headers`（全量 156 个分片，约 27 GiB）
> - `transactions` / `receipts` / `transaction_senders` / `account_changesets` / `storage_changesets` 仅拉取最新一个分片（覆盖 minimal 保留窗口）

安装依赖：

```bash
sudo apt-get install -y aria2 zstd
```

从 [chain.base.org/snapshots](https://chain.base.org/snapshots) 获取最新的 `manifest.json`（下面以 `1798761612` 为例）：

```bash
cd /storage/node/base
curl -fsSL -o manifest.json https://mainnet-v2-snapshots.base.org/1798761612/manifest.json
```

> 说明：不要直接用 Python `urllib` 拉 `manifest.json`，Cloudflare 会拦截默认 User-Agent 返回 `403`，先用 `curl` 落到本地再读取。

使用脚本按 `manifest.json` 中的**完整真实路径**下载并解压（零 `404`、支持断点续传、每解压完一个分片立刻删压缩包省空间）：

```bash
cat << 'EOF' > /storage/node/base/download_base_minimal.py
import json, os, subprocess

MANIFEST_PATH = "/storage/node/base/manifest.json"
OUT_DIR = "/storage/node/base/node/reth-data"
TMP_DIR = "/storage/node/base/tmp_dl"

os.makedirs(OUT_DIR, exist_ok=True)
os.makedirs(TMP_DIR, exist_ok=True)

with open(MANIFEST_PATH) as r:
    m = json.load(r)

base_url = m["base_url"].rstrip("/")

def dl_and_extract(rel_path):
    url = f"{base_url}/{rel_path}"
    fname = os.path.basename(rel_path)
    tmp_path = os.path.join(TMP_DIR, fname)
    done_flag = tmp_path + ".done"
    if os.path.exists(done_flag):
        print(f"[SKIP] {rel_path}")
        return
    print(f"[DL] {url}")
    subprocess.run(["aria2c", "-x16", "-s16", "-c", "-d", TMP_DIR, "-o", fname, url], check=True)
    print(f"[EXTRACT] {fname}")
    subprocess.run(["tar", "-I", "zstd", "-xf", tmp_path, "-C", OUT_DIR], check=True)
    os.remove(tmp_path)
    open(done_flag, "w").close()

# 1) 全量 headers (156 chunks, ~27 GiB)
for rel in m["components"]["headers"]["chunk_files"]:
    dl_and_extract(rel)

# 2) 其他组件仅取最新一个 chunk (覆盖 minimal 的 10,064 块窗口)
for comp in ["transactions", "receipts", "transaction_senders", "account_changesets", "storage_changesets"]:
    dl_and_extract(m["components"][comp]["chunk_files"][-1])

# 3) state (~668 GiB 压缩包，解压后 mdbx.dat 约 1.1 TB)
dl_and_extract(m["components"]["state"]["file"])

print("ALL DONE!")
EOF

python3 /storage/node/base/download_base_minimal.py
```

完成后确认目录结构并清理临时文件：

```bash
ls -lh /storage/node/base/node/reth-data/db/mdbx.dat
ls /storage/node/base/node/reth-data/static_files/ | wc -l
rm -rf /storage/node/base/tmp_dl /storage/node/base/download_base_minimal.py /storage/node/base/manifest.json
```

# 5. 修改配置

- `.env` 文件

```bash
CLIENT=reth
HOST_DATA_DIR=./reth-data
USE_BASE_CONSENSUS=false
```

- `.env.mainnet`：新版 `base/node` 已移除 `OP_NODE_*`，只需修改 `BASE_NODE_*` 指向本地 ETH L1，并按需开启自动裁剪 `RETH_PRUNING_ARGS`：

```bash
BASE_NODE_L1_ETH_RPC=http://172.17.0.1:7001
BASE_NODE_L1_BEACON=http://172.17.0.1:5052

# 开启自动裁剪（保留最近 50,000 个块 ≈ Base 约 2.8 小时，按需调整但需 > 10064）
# 注意：Reth 不支持在已长期以 archive 运行的旧库上直接原地切换到 pruned，需在初始化时确定
RETH_PRUNING_ARGS="--prune.senderrecovery.distance=50000 --prune.transactionlookup.distance=50000 --prune.receipts.distance=50000 --prune.accounthistory.distance=50000 --prune.storagehistory.distance=50000 --prune.bodies.distance=50000"
```

- `docker-compose.yml`：
  - 将 `P2P_PORT` / `DISCOVERY_PORT` 改为 `30304`（避开 ETH L1 Reth 占用的 `30303`）；
  - 将 `V5_DISCOVERY_PORT` 改为 `9201`（避开 ETH L1 Reth 占用的 `9200/udp`）；
  - 将 HTTP/WS RPC 绑定到 `127.0.0.1:8555` / `127.0.0.1:8556`（避免直接暴露公网）；
  - 挂载 `./execution-entrypoint:/app/execution-entrypoint:ro` 覆盖已移除 `--rollup.disable-tx-pool-gossip` 的启动脚本。

```yml
services:
  execution:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      - P2P_PORT=30304
      - DISCOVERY_PORT=30304
      - V5_DISCOVERY_PORT=9201
    ports:
      - "127.0.0.1:8555:8545" # RPC
      - "127.0.0.1:8556:8546" # websocket
      - "7301:6060" # metrics
      - "30304:30304" # P2P TCP
      - "30304:30304/udp" # P2P UDP
      - "9201:9201/udp" # discv5 UDP
    command: ["bash", "./execution-entrypoint"]
    volumes:
      - ${HOST_DATA_DIR:-./reth-data}:/data
      - ./execution-entrypoint:/app/execution-entrypoint:ro
    env_file:
      - ${NETWORK_ENV:-.env.mainnet} # Use .env.mainnet by default, override with .env.sepolia for testnet
  node:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    depends_on:
      - execution
    ports:
      - "127.0.0.1:7545:8545" # RPC
      - "9222:9222" # P2P TCP
      - "9222:9222/udp" # P2P UDP
      - "7300:7300" # metrics
      - "6060:6060" # pprof
    command: ["bash", "./consensus-entrypoint"]
    env_file:
      - ${NETWORK_ENV:-.env.mainnet} # Use .env.mainnet by default, override with .env.sepolia for testnet
```

# 6. 构建并启动

```bash
cd /storage/node/base/node
docker compose build && docker compose up -d
```

> 首次编译 Rust 二进制约需 20 分钟，建议在 `tmux` 中执行。

查看状态：

```bash
docker compose logs -f execution
docker compose logs -f node
```

确认裁剪参数已生效：

```bash
docker compose logs execution | grep "Pruner initialized" | tail -n 1
```

正常输出应包含 `Some(Distance(50000))`。

后续同步好之后，RPC 如下：

- HTTP:

```
http://127.0.0.1:8555
```

- WS:

```
ws://127.0.0.1:8556
```

- IPC:

```
/storage/node/base/node/reth-data/reth.ipc
```

# 7. 常用指令

查看日志：

```bash
# 查看共识层日志（base-consensus）
docker compose logs -f node

# 查看执行层日志（base-reth-node）
docker compose logs -f execution

# 只看 Status（peer 数、当前 stage 和 checkpoint）
docker compose logs execution | grep '"Status"' | tail -n 10
```

查看当前同步进度：

```bash
# 查看当前最新区块号
curl -s -X POST http://127.0.0.1:8555 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  | python3 -c "import sys,json; print(int(json.load(sys.stdin)['result'], 16))"

# 查看同步状态（如果返回 false 表示已同步完成）
curl -s -X POST http://127.0.0.1:8555 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_syncing","params":[],"id":1}'
```

查看节点数：

```bash
# 查看 peer 连接数
curl -s -X POST http://127.0.0.1:8555 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"net_peerCount","params":[],"id":1}' \
  | python3 -c "import sys,json; print('peers:', int(json.load(sys.stdin)['result'], 16))"
```

# 8. 踩坑记录（Troubleshooting）

1. **`Invalid JWT: Authorization header is missing or invalid`（正常现象）**
   - `consensus-entrypoint` 启动前会故意不带 JWT 请求 `http://execution:8551`，等待返回 HTTP `401` 作为就绪探针，所以日志里出现这一次报错是正常的。
2. **`base-reth-node download` 报 `headers-*.tar.zst 404`**
   - 旧版（如 `v1.2.0`）会丢掉 `manifest.json` 里的 `static_files/` 或时间戳目录前缀；直接按本文第 4 步用 Python 读取 `manifest.json` 拼完整路径下载即可。
3. **`connected_peers: 0` 一直不追块**
   - 主要原因通常是 `versions.env` 里的 `base-reth-node` 版本太老（如 `v1.2.0`），升级到最新正式版（如 `v1.7.0`）并确保 `P2P_PORT` / `DISCOVERY_PORT`（`30304`）和 `V5_DISCOVERY_PORT`（`9201`）与宿主机端口映射一一对应即可。
4. **`error: unexpected argument '--rollup.disable-tx-pool-gossip'`**
   - `v1.7.0` 已移除该参数，从 `execution-entrypoint` 中删掉并挂载进容器即可，无需重新编译。
5. **重启 `execution` 后 `node` 报 `backend connection task has stopped`**
   - `node` 还握着旧的 WebSocket Engine API 连接，执行 `docker compose restart node` 即可恢复。







