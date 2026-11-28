# codex-delegation

> Codex 写代码很快，但需求说不清，它就会自己补出一堆多余逻辑。让 Claude 想清楚怎么改，Codex 只照着写。

codex-delegation 规定 Claude 把写代码交给 Codex（`codex exec`）时的做法：根因和方案由 Claude 查清；每次只交一小步，需求写到函数级，列出允许改的文件和明确禁止的写法；Codex 交回后，Claude 核对改动范围、逐行读 diff、自己跑测试，写错就还原重做，不叠补丁。

## 安装

```bash
npx skills add Zhangs-11/zs-skills --skill codex-delegation
```

## 你可以这样说

- “这个修复能用 Codex 写的就交给 Codex，但要跟它说清楚怎么写。”
- “用 Codex 实现这个功能，一步一步来，每步你先核对再继续。”
- “Codex 改完你逐行看一遍 diff，多余的逻辑都删掉。”

## 前置条件

- [ ] 本机或可 ssh 到的机器上装了 Codex CLI，并且已登录。
- [ ] 要改的仓库能建独立 worktree。
