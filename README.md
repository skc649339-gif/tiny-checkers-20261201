[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/skc649339-gif/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/skc649339-gif/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

参赛悬赏：[make.fun · The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201)

# Tiny Checkers r2

Python 3.13 英式跳棋引擎。以本目录为参赛仓库根目录，设置官方裁判的
`MAKEFUN_ENV_URL` 后运行 `python main.py`。引擎会继续请求对局，直到裁判返回 `done`。

搜索使用位棋盘、迭代加深 alpha-beta、置换表和历史排序。普通叶节点继续搜索强制吃子。
走法使用固定顺序，每手最多搜索 13,750 个节点，预算耗尽时采用最后完整一层的走法。

裁判给出的合法走法决定根节点的候选。引擎在内部生成完整连跳，普通棋子到达底线后结束当手。
裁判的 40 个无吃子半回合与 400 个总半回合上限也纳入搜索的终局判定。

入口由官方 make.fun CLI 压缩。可用 Python 标准库还原原始源码，以便审阅和打包会话记录。
在参赛仓库根目录运行下面的命令即可。可保留还原的文件供 `makefun bundle --compress-source main.py=r2-engine.py` 使用。提交快照只包含入口、许可证和本说明。

```sh
python -c "import ast,lzma,pathlib; p=pathlib.Path; t=ast.parse(p('main.py').read_bytes()); s=next(n.value for n in ast.walk(t) if isinstance(n,ast.Constant) and isinstance(n.value,str) and len(n.value)>200); p('r2-engine.py').write_bytes(lzma.decompress(s.encode('latin1')))"
```

用 `makefun check --commit HEAD` 校验 Git 快照。解压出的 `r2-engine.py` 只供源码审阅和记录打包。
