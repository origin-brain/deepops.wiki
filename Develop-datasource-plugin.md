Our goal in this doc is to develop a panel plugin named `victoriaMetrics1`, we named with `1` because there already exists a `victoriaMetrics` panel.

As we already know how to develop a panel plugin, so let's have a quick tutorial of how to develop a datasource plugin.


## Create plugin & install

Enter `DATAV_ROOT/ui/external-plugins/datasource` directory, copy the `victoriaMetrics` plugin directory and rename it to `victoriaMetrics1`, then rename `victoriaMetrics.svg` to `victoriaMetrics1.svg`: 

<img width="157" alt="image" src="https://github.com/data-observe/datav/assets/7036754/19854ea5-8055-4324-b29d-7ed739e7697e">


<img width="272" alt="WeChat57537860b8344618b823a0ead56920cf" src="https://github.com/data-observe/datav/assets/7036754/7506d44a-15b9-45bc-a46d-da7ef7e72fa2">

Now you should have a code layout as above, next, rename `candlestick1/candlestick.svg` to `candlestick1/candlestick1.svg`. **In datav , the icon of external plugin must has a same name as plugin directory for automatically install**.

<img width="157" alt="image" src="https://github.com/data-observe/datav/assets/7036754/d392a8fe-3b74-494b-82b7-6e55946dc5ec">

## Install plugin

Since we have prepared our plugin source codes, now let's install it to the source code of Datav.

Execute the script in `DATAV_ROOT/ui/external-plugins` :

```bash
go run buildPlugins.go
2023/09/26 09:49:08 Generate panel plugins file successfully!
```

That's super easy, at this time, our new plugin `candlestick1` is installed, you can develop this plugin now, but before start, we need to understand what has happened after calling the script.