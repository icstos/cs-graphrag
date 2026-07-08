# 引言

```shell
graphrag init # 直接回车默认，后面再改
# Specify the default chat model to use [gpt-4.1]: 
# Specify the default embedding model to use [text-embedding-3-large]: 
```

```ini  
graphrag_demo/
├── .env                  # 存放 API Key 环境变量
├── settings.yaml         # 核心配置文件
├── input/                # 存放待处理的文本文件
├── output/               # 索引产物输出目录（自动生成）
└── prompts/              # Prompt 模板目录（自动生成）
```

每次升级 GraphRAG 小版本后，建议重新运行 graphrag init --force 刷新配置格式，否则可能因配置结构变更导致运行报错。注意该命令会覆盖现有的 settings.yaml 和 prompts，建议先备份。
