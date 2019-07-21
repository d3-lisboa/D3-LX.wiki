### The Problem

So far we have been working with data that looks like this

```
symbol,date,price
MSFT,Jan 2000,39.81
MSFT,Feb 2000,36.35
MSFT,Mar 2000,43.22
```

But what if we have data that looks like this?

```
"iyear","Belgium","Denmark","France","Germany","Greece","Ireland","Italy","Luxembourg","Netherlands","Portugal","Spain","United Kingdom"
2000,0,0,0,2,0,0,1,0,0,0,0,57
2006,0,0,1,2,0,1,0,0,0,0,2,0
```

This is a common d3 issue. Long Data vs Wide Data. And sometimes we want to convert from one to the other. We might want both formats, and we might want to switch formats too, depending on what we want to group

### Switching from Long Data to Wide Data

```
    var orig_data = dsv.parse(raw);
    var data = [];
    orig_data.forEach( function(row) {
    
      Object.keys(row).forEach( function(colname) {
      // Ignore 'State' and 'Value' columns
      if(colname == "iyear" || colname == "price") {
        return
      }
      data.push({"date": row["iyear"], "price": row[colname], "country": colname});
    });
  console.table(orig_data)
  console.table(data)
```

this is how to convert wide data to long data

[[images/wide.jpeg]]


http://jonathansoma.com/tutorials/d3/wide-vs-long-data/