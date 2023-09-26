Our goal in this doc is to develop a panel plugin named `candlestick1`, we named with `1` because there already exists a `candlestick` panel.

## Create plugin

The simplest way of creating a panel plugin is just copy a existing external plugin. 

You can copy [demo](https://github.com/data-observe/panel-plugin-demo) plugin for start, because it is a very simple and clean plugin, but our goal is to create a `canclestick1` plugin, so we should copy the `candlestick` plugin directory for start.

### create candlestick1 directory

First, enter `DATAV_ROOT/ui/external-plugins/panel` directory, you should see there is already a `candlestick` panel in it, let's copy this panel and rename to `candlestick1`.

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

That's super easy, at this time, our new plugin `candlestick1` is installed, you can develop this plugin now, but before 


## Installed plugin files