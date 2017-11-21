[返回设计](../Design.md)

# 用户信息

> 其实这个表是用来存储账户信息的，用户信息保存到```user_profile```表中

```php
$this->createTable('{{%user}}', [
    'id' => $this->primaryKey(),
    'username' => $this->string()->notNull()->unique(),
    'auth_key' => $this->string(32),
    'password_hash' => $this->string()->notNull(),
    'password_reset_token' => $this->string()->unique(),
    'email' => $this->string()->unique(),
    'nickname' => $this->string(32)->uniqid(),
    'status' => $this->smallInteger()->notNull()->defaultValue(1),
    'created_at' => $this->integer()->notNull(),
    'updated_at' => $this->integer()->notNull(),
], $tableOptions);
```

[返回设计](../Design.md)
