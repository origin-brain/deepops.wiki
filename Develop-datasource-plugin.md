Our goal in this doc is to develop a panel plugin named `victoriaMetrics1`, we named with `1` because there already exists a `victoriaMetrics` panel.

As we already know how to develop a panel plugin, so let's have a quick tutorial of how to develop a datasource plugin.


## Create plugin & install

Enter `DATAV_ROOT/ui/external-plugins/datasource` directory, copy the `victoriaMetrics` plugin directory and rename it to `victoriaMetrics1`, then rename `victoriaMetrics.svg` to `victoriaMetrics1.svg`: 

<img width="157" alt="image" src="https://github.com/data-observe/datav/assets/7036754/19854ea5-8055-4324-b29d-7ed739e7697e">

Then enter `DATAV_ROOT/ui/external-plugins` and run `buildPlugins.go` to install external plugins:

```bash
go run buildPlugins.go
2023/09/26 09:49:08 Generate panel plugins file successfully!
```

Now the new plugin is already created, you can try to use it to create a new datasource.

<img width="589" alt="image" src="https://github.com/data-observe/datav/assets/7036754/f867c8a5-c7c5-4b46-9e38-7a4608e76529">

## Develop plugin

It's time to develop our new datasource plugin, enter the source code directory of the new plugin : `ui/src/views/dashboard/plugins/external/datasource/victoriaMetrics`. 

<img width="236" alt="image" src="https://github.com/data-observe/datav/assets/7036754/316251b9-f64a-4314-8249-44a703e253e1">

Let's look at `index.ts`.

### index.ts

```js
const vmComponents: DatasourcePluginComponents = {
    datasourceEditor: DatasourceEditor,
    variableEditor:VariableEditor,
    queryEditor: QueryEditor,
    
    // defined in query_runner.ts
    runQuery: runQuery,
    testDatasource: testDatasource,
    replaceQueryWithVariables: replaceQueryWithVariables,
    queryVariableValues: queryVariableValues,
    queryAlerts: queryAlerts,
}

export default  vmComponents
```

This file export all the api of `victoriaMetrics1` plugin that Datav requires, including: 

- **datasourceEditor**: used in creating/editing datasource

     <img width="610" alt="image" src="https://github.com/data-observe/datav/assets/7036754/ae6c28c9-f48a-483e-b959-94a84600b61d">

     The `URL` field in above image is defined in `DatasourceEdtitor`, other fields are common fields which defined in `ui/src/views/datasource/Editor.tsx`.

- **variableEditor**: used in creating/editing variables, defines how to get variables from datasource

     ![image](https://github.com/data-observe/datav/assets/7036754/b7bc5dc5-cf4a-4283-a3b5-1d9d47c4bfca)

     The area around with red line is defined in our `VaribleEditor`

- **queryEditor**: use in panel editor, defines how to query panel data from datasource

     ![image](https://github.com/data-observe/datav/assets/7036754/f0b3331c-cb77-45f9-899f-d205ab298d47)

     The area around with red line is defined in `QueryEditor`

- **runQuery**: this function executes the query and get data from datasource
     
     ```js
      const res: any = await requestApi.get(`/proxy/${ds.id}/api/v1/query_range?query=${q.metrics}&start=${alignedStart}&end=${end}&step=${q.interval}`)
     ```

- **testDatasource**: test datasource connect status, used in creating/editing datasource

    ![image](https://github.com/data-observe/datav/assets/7036754/b568e7dd-01f6-420e-b1d5-95afce98c366)
        
- **replaceQueryWithVariables**: defines how to replace query with variables before executing `runQuery`

    ![image](https://github.com/data-observe/datav/assets/7036754/e788333d-29fd-43f4-bb0e-ca2a37c26c6a)
    
    As shown in above image, the `${job}` variable will be replaced in our `replaceQueryWithVariables` function

- **queryVariableValues**: assuming you have a variable named `test`, its values are get from datasource `victoriaMetrics1`, then the query logic is defined in `queryVariableValues`

- **queryAlerts**: query alerts from datasource and render the result in `Alert` panel or `Graph` panel which correlate with alerts


