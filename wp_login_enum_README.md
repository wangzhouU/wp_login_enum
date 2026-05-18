# WP Login Enum

基于 WordPress 登录错误消息差异的用户名枚举工具。

## 原理

WordPress 在 `/wp-login.php` 登录失败时，根据用户名是否存在返回**不同的错误提示**：

```
用户名存在 + 密码错误:
  "Error: The password you entered for the username xxx is incorrect."

用户名不存在:
  "Error: Unknown username. Check again or try your email address."
```

脚本向目标发送 `POST` 请求（候选用户名 + 任意错误密码），通过正则匹配响应体中的错误消息类型，判断用户名是否存在。

## 安装

```bash
pip install requests
```

Python 3.7+，仅依赖 `requests` 标准库。

## 使用

### 基础用法

```bash
# 从文件加载用户名字典
python wp_login_enum.py -u http://target.com -U userlist.txt

# 直接传逗号分隔的用户名（小范围验证）
python wp_login_enum.py -u http://target.com -U admin,root,editor,test

# 保存存在的用户名到文件
python wp_login_enum.py -u http://target.com -U userlist.txt -o found.txt
```

### 全参数

```
usage: wp_login_enum.py -u URL -U USERS [-t THREADS] [-p PASSWORD]
                        [--timeout TIMEOUT] [--proxy PROXY] [-o OUTPUT]

参数:
  -u, --url        WordPress 站点 URL（必填）
  -U, --users      用户名字典文件 或 逗号分隔列表（必填）
  -t, --threads    并发线程数，默认 10
  -p, --password   统一使用的错误密码，默认 InvalidP@ssw0rd!
  --timeout        单请求超时秒数，默认 15
  --proxy          HTTP 代理，例 http://127.0.0.1:8080
  -o, --output     将存在的用户名写入文件
```

### 场景示例

```bash
# 慢速隐蔽模式（对抗速率限制 / WAF）
python wp_login_enum.py -u http://target.com -U userlist.txt -t 1

# 走 Burp Suite 抓包分析
python wp_login_enum.py -u https://target.com -U userlist.txt --proxy http://127.0.0.1:8080

# 走 Tor 代理
python wp_login_enum.py -u http://target.onion -U userlist.txt --proxy socks5://127.0.0.1:9050
```

## 输出示例

```
[*] 目标: http://192.168.8.235
[*] 载入 10205 个待检测用户名
[*] 获取初始 cookie: GET http://192.168.8.235/wp-login.php
    状态码 200, cookie: {'wordpress_test_cookie': 'WP+Cookie+check'}
[*] 发送锚点请求 (用户名: wp_enum_ghost_nonexist_31415926) ...
    锚点响应: 用户不存在

[*] 开始枚举 10205 个用户名 (线程数=10)

  [+] admin                        存在  (密码错误 → 用户存在)
  [+] editor                       存在  (密码错误 → 用户存在)

============================================================
结果汇总
============================================================
存在 (2):
  [+] admin
  [+] editor

不存在 (10203)
请求失败 (0)
```

## 开发思路

详见正文[开发思路](#)部分，核心设计决策：

| 决策 | 原因 |
|------|------|
| `requests.Session()` 复用连接 | 复用 TCP + 自动管理 cookie，比每次新建连接快数十倍 |
| 锚点请求 | 用确定不存在的用户名先验证目标响应特征是否可用 |
| 移除 `testcookie=1` | 避免触发 WordPress cookie 检查导致全量误判 |
| `allow_redirects=False` | 登录失败直接返回 200，跟随重定向会丢失错误消息 |
| 正则而非字符串相等 | 不同版本/语言的 WordPress 错误消息措辞有差异 |

## 支持的 WordPress 语言

- 英语 (English)
- 简体中文
- 法语 (Français)
- 西班牙语 (Español)
- 德语 (Deutsch)

## 防御建议

1. 在 `functions.php` 中添加以下代码统一登录错误消息：

```php
add_filter('login_errors', function() {
    return '登录失败，请重试。';
});
```

2. 安装 Wordfence 等安全插件，开启登录防护。

3. 限制 `/wp-login.php` 的请求频率（Nginx `limit_req` 或 fail2ban）。

## License

仅用于授权的安全测试和学习目的。
