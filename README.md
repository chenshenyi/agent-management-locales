# agent-management-locales

Agent Management 的介面語言：一種語言一個資料型 extension，不含程式。

- `plugins/locale-*/messages.toml`：英文原文對翻譯，整個 App 與命令列都在這一份。
- `plugins/locale-*/plugin.json`：名稱、說明、版本。改了內容就升版本，已安裝的才會提示更新。
- `.agent-management/marketplace.json`：市集清單，新的語言要加在這裡。

檢查有沒有漏翻、佔位是否一致，在 Agent Management 的 repo 裡跑：

```sh
AM_LOCALES=<這個 repo>/plugins cargo test --bin agent-management messages
```

加入 `agent-management-plugins` 市集時，App 會一起加入旁邊的這個 repo。
