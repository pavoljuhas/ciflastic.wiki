# ciflastic wiki

## memorable search queries from kibana

* score by proximity to the c parameter

```
GET /codall/_search?
{
  "query" : {"match_all": {}},
  "sort" : {
        "_script" : {
            "type" : "number",
            "script" : {
                "lang": "expression",
                "source": "abs(wanted - doc['c'])",
                "params" : {
                  "wanted" : 34.1
                }
            },
            "order" : "asc"
        }
    }
}
```