# Available default actions

| Action | Keys | Description |
| --- | --- | --- |
| get | {source} | get data from store, when source is `store_name.path_to_value` or only `store_name` |
| set | {source, value} | set data to store |
| push | {source, res, value, unique} | push `object` to storage collection |
| get_collection | {source, query_variables} | get collection from store |
| push_collection | {source, value, unique} | push collection to storage collection |
| set_blocks | {value} | set blocks collection |
| resolve_mutation | {} | send data to database |
| --- | --- | --- |
| routerPush | vue router params | vue router wrapper |
| routerQuery | query object | push query string |
| routerDelQuery | query keys array | remove query params by keys |
| --- | --- | --- |
| run_event | event_slug | run register event |

