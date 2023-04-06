## Graphs

```
        "graphs": [
          {
            "graph_type": {
              "name": "Graph type:",
              "type": "categorical",
              "categories": [
                "Boxplot",
                "Histogram"
              ],
              "default": "Boxplot"
            },
            "group_by": {
              "name": "Group by:",
              "type": "categorical",
              "categories": [
                "None",
                "Sample",
                "Protein ID"
              ],
              "default": "None"
            }
          },
          {
            "graph_type_quantites": {
              "name": "Graph type – Imputed Values:",
              "type": "categorical",
              "categories": [
                "Bar chart",
                "Pie chart"
              ],
              "default": "Pie chart"
            }
          }
        ]
```
In the graphs list, each dict are the args for one graph. Over all of these graphs, the argument keys have to be unique. That is why graph_type_quantites and graph_type have to be different.

## Fill & Fill_dynamic keys
```
          "grouping": {
            "name": "Grouping",
            "type": "categorical",
            "fill": "metadata_columns",
            "fill_dynamic":  ["group1", "group2"],
            "categories": [],
            "default": null
          },
          "group1": {
            "name": "Group 1",
            "type": "categorical",
            "fill": "metadata_column_data",
            "categories": [],
            "default": null
          },
          "group2": {
            "name": "Group 2",
            "type": "categorical",
            "fill": "metadata_column_data",
            "categories": [],
            "default": null
          },
```
Use the key `fill` if a field in the frontend needs additional information that cannot be stored in the workflow_meta_file, e.g. if it needs to be filled with data from the metadata dataframe. The value should be a meaningful string.

The key `fill_dynamic` is meant for fields whose value or input is crucial to fill other fields dynamically. For example, changing the column by which you group ("grouping") should change the categories you can select for group1 and group2 (in this case, each row of the selected column). These fields which will be filled must be specified as a list of keys.

