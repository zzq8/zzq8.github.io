```json
Stputil.Login (maps.get(0).get("user_id")) ；
```



基本就是用 Stputil 就可以了

---



`stp` 是 **sa-token-permission** 的缩写，可以理解为“Sa-Token 权限认证”。

Sa-Token 第一版源码中，`StpLogic` 的类注释已经写明：

```
/**
 * sa-token 权限验证，逻辑实现类
 * (stp = sa-token-permission 的缩写)
 */
```

对应关系：

- `StpUtil`：面向业务代码的权限认证工具类
- `StpLogic`：底层的核心逻辑实现
- `StpInterface`：提供角色、权限数据的扩展接口

后来 `StpUtil` 的职责扩展到了登录、注销、Session、踢人下线等，但 `Stp` 这个前缀一直保留了下来。
