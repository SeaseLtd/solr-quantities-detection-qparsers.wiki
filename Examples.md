# Simplest quantity detection

```js
    {
      "capacity": {
        "unit": "cl"
      }
    }
```

| input query| q    | bq         | bf     |
| ---------- | -----| ---------- |--------| 
| beer 25cl  | beer | capacity:25| N.A.   |
| beer 25 cl | beer | capacity:25| N.A.   |
| beer 25 Cl | beer | capacity:25| N.A.   |

Note that the quantity detection is case-insensitive and it doesn't take in account whitespaces between amounts and units. 