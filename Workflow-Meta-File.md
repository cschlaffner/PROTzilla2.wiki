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


## Dynamic inputs
By dynamic inputs it is meant when a specific fields are displayed based on the input chosen in another field. This is structured in the `workflow_meta` file as follows:

```
      "method_name": {
        "name": "a method",
        "description":"Description of a Method",
        "parameters": {
          "param1": {
            "name": "param1",
            "type": "categorical_dynamic",
            "categories": ["euclidean", "manhattan", "long island"],
            "default": "euclidean",
            "dynamic_parameters": {
              "euclidean": ["param21"],
              "manhattan": ["param22"]
            }
          },
          "param21": {
            "name": "show when euclidian is selected im param1",
            "type": "categorical_dynamic",
            "categories": ["category3", "category4"],
            "default": "category3",
            "dynamic_parameters": {
              "category3": ["param3"]
            },
            "dynamic": true
          },
          "param22": {
            "name": "show when manhattan is selected in param1",
            "type": "numeric",
            "min": 0,
            "max": 4294967295,
            "step": 1,
            "default": 42,
            "dynamic": true
          },
          "param3": {
            "name": "show when category3 is selected in param21 is selected",
            "type": "categorical",
            "categories": ["random category", "another category"],
            "default": "random category",
            "dynamic": true
          }
        }
      }
```
- The field that triggers the dynamic behavior, has the type `categorical_dynamic`. A categorical_dynamic parameter has the key `dynamic_parameters`, that describes which parameters should be loaded depending on the category selected
- Parameters that are loaded dynamically have the key `dynamic` set to `true`

This structure can be recursively repeated, since a parameter that is dynamically loaded can also have the type `categorical_dynamic` e.g. `param21` 

## Named Outputs
If named outputs have the key "sorted", the second dropdown with the outputs of the named step will appear sorted in the frontend.
```
"parameters": {
          "param": {
            "name": "param name",
            "type": "named_output",
            "sorted": true,
            "default": [
              null,
              null
            ]
          },
         }
```
