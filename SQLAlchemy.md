As ORM for Python

- [URI](https://docs.sqlalchemy.org/en/20/core/engines.html#supported-databases)
  - ![image](https://user-images.githubusercontent.com/7227589/205008642-1899120d-8752-49d4-b6e7-e1e38f55d25f.png)

# Best practices
上下文管理器即tx manager
```
with Session(engine) as session:
    # 在这里做查询或提交
    ...
    session.commit()
# 离开 with 块时自动 close()
```

## Adoption
- Python community (Flask)
- Apache SuperSet