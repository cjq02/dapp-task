# Task1 提交作业模板

**姓名：**  
**学号/编号：**  
**提交日期：** 2026-02-10  

---

## 一、任务 1：区块链读写

### 1.1 完成情况

| 项 | 完成 | 说明 |
|----|:----:|------|
| 环境搭建（Go、go-ethereum、SEPOLIA_RPC_URL） | ☑ | 已配置 .env 与 SEPOLIA_RPC_URL |
| 查询区块：运行 query-block，输出区块信息 | ☑ | 见下方运行结果，区块 10223085 |
| 发送交易：运行 send-eth，完成转账并输出交易哈希 | ☑ | 已转 0.1 ETH，交易已确认 |


### 1.2 运行结果

**查询区块（可贴终端输出或截图）：**

```
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/blockchain-read-write$ export BLOCK_NUMBER=10223085
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/blockchain-read-write$ go run ./query-block/
=== 区块信息 (Sepolia) ===
区块号: 10223085
区块哈希: 0x2d5c4335cf942353cf9da6ead9c7e05105aa0c96b44a993e08257ffb626e6193
父区块哈希: 0x2bc51f993963a3782c94ad6ee8e9f97dfe979d7c4e559d93b6d0089d4ff861c2
时间戳: 2026-02-09 07:49:00 UTC
交易数量: 122
Gas 使用: 17018540
Gas 上限: 60000000
=== 完成 ===
```

**发送交易（可贴终端输出或截图，注意脱敏私钥/地址）：**

```
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/blockchain-read-write$ go run ./send-eth
=== 发送 ETH 转账 (Sepolia) ===
请输入转账金额 (ETH): 0.1
发送方: 0x085f0145202298585e699371eb3CFb1441f65110
接收方: 0x539F128f1Cd5877cA3712ba33f9E78EdFcC7eFAD
金额: 0.1 ETH
交易哈希: 0xbf797dfd4f4c5dc34a46a22aa069363d5e49f4cb5179111c793042dd28816cec
查看: https://sepolia.etherscan.io/tx/0xbf797dfd4f4c5dc34a46a22aa069363d5e49f4cb5179111c793042dd28816cec

等待交易确认...
✅ 交易成功
交易耗时: 27.466s
=== 完成 ===
```

---

## 二、任务 2：合约代码生成

### 2.1 完成情况

| 项 | 完成 | 说明 |
|----|:----:|------|
| 编写 Counter.sol 并编译得到 ABI/BIN | ☑ | solcjs 生成 .bin / .abi |
| 使用 abigen 生成 Go 绑定（contract/counter.go） | ☑ | 已生成 counter.go |
| 部署合约：运行 deploy-counter，获得合约地址 | ☑ | 见下方，约 13.4s 部署完成 |
| 调用合约：运行 call-counter，完成 increment 并输出 count | ☑ | count 0→1，交易已确认 |


### 2.2 运行结果

**部署合约（可贴终端输出或截图）：**

```
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen$ cd contract/
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen/contract$ solcjs --bin Counter.sol
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen/contract$ solcjs --abi Counter.sol
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen/contract$ abigen --bin=Counter_sol_Counter.bin --abi=Counter_sol_Counter.abi --pkg=counter --out=counter.go
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen/contract$ cd ..
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen$ go run ./deploy-counter
部署交易已发送: 0x6df5cfd35a611667ad27b61b5856b32af163689286346f55eb93603f3ce74ec6
合约已部署，地址: 0x93d34e663812cD52Ba0f7d0bf608Df9f09A97DaF
部署耗时: 13.419s
```

**调用合约（可贴终端输出或截图）：**

```
cjq_ubuntu@LAPTOP-CJQ:~/web3/projects/dapp-task/task1/contract-codegen$ go run ./call-counter
当前 count: 0
Increment 交易已发送: 0x7491a3be26d0436493c30c924a62408e9562b2da9f499c749b16b10099e886df
交易耗时: 13.652s
调用后 count: 1
```

**合约地址（Sepolia）：** `0x93d34e663812cD52Ba0f7d0bf608Df9f09A97DaF`

---

## 三、备注

- **环境**：WSL2 (Linux)，Go + go-ethereum，Sepolia 测试网。
- **发送交易**：地址已脱敏展示，未包含私钥；交易哈希可在 Etherscan 查看。
- **合约**：Counter 使用 solcjs 编译、abigen 生成 Go 绑定，部署与调用均成功。

---

*提交时可将本文件重命名为「姓名_Task1_提交.md」或按课程要求命名。*
