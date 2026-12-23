# GeodataPipeline.
├── CLAUDE.md                 # 给 agent 的总说明：项目目标、目录、规矩
├── .cursor/rules/            # Cursor 读的规则，可与 CLAUDE.md 同步
├── docs/
│   ├── datasets/
│   │   ├── era5land.md       # 数据卡：变量、单位、时间约定、已知的坑
│   │   ├── modis_mcd43.md
│   │   └── promice.md
│   └── qc_rules.md           # 质检规则和每条规则的来由
├── src/era5tools/
│   ├── fetch.py              # 下载：断点续传、重试
│   ├── grid.py               # 重网格化、时空对齐
│   ├── qc.py                 # 质检：返回标记，不直接删数据
│   ├── match.py              # 格点–站点配对
│   └── plot.py               # 出图，固定色标
├── tools/                    # 把上面的函数包装成 agent 能调用的工具
├── tests/                    # 每个函数的单元测试
├── evals/                    # agent 测试集：问题 + 标准答案
└── runs/                     # 每次运行的记录：参数、数据版本、结果
