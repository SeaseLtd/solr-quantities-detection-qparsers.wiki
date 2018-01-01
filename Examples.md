# Simplest quantity detection
In this example we have just one unit with one allowed form. 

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
| 25 Cl      | \*:\*  | capacity:25| N.A.   |

Note that 

* the quantity detection is case-insensitive and it doesn't take in account whitespaces between amounts and units
* after isolating quantities, if the resulting q is empty then is will replaced with a MatchAllDocsQuery (\*:\*) 

# Boost
In this example we have two units configured. Both of them declare one single allowed form, but the first provides an additional boost factor.
 
```js
    {
      "capacity": {
        "unit": "lt",
        "boost": 1.2
      },
      "voltage": {
        "unit": "v"
      }
    }
```

| input query       | q      | bq                            | bf     |
| ----------------- | -------| ----------------------------- |--------| 
| fridge 125lt 120v | fridge | capacity:125^1.2 voltage:120  | N.A.   |
| 125lt 120v        | \*:\*  | capacity:125^1.2 voltage:120  | N.A.   |