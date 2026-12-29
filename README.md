> [!NOTE]
> git submoduleとして管理しているhugo themeが必要。`make run-watch`と`make run-ignore-cache`は、themeが無ければ自動で取得する。`hugo`を直接実行する場合は、cloneやworktree作成の直後に一度`make init`を実行する(themeが無いとページが真っ白になるため)
> 
> あとは`Makefile`参照のこと
