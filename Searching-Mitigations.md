There is extensive use of postgresql to_tsvector within the querying

to_tsvector is called as part of the post build to produce a vector of words and their location in the document.

Vectors start counting from 1 (ie the first word), noting that some short words are not vectorized (such as 'a').

To compare 2 vectors, you can use the @@, ie tsv @@ tsqry.

You can combine multiple vectors together using the boolean operators (eg, &&).

A working example in a SQL query:

```sql
SELECT 
	tsv, tsqry1, tsqry2, 
	tsv @@ (tsqry1 && tsqry2) as exists 
	from (
		SELECT 
			to_tsvector('english', 'a fat cat sat on a mat - it ate a fat rats') as tsv, 
			to_tsquery('english_nostop', 'fat') AS tsqry1,
			to_tsquery('english_nostop', 'cat') AS tsqry2
	)
```

Output:

|tsv|	tsqry1|	tsqry2|	exists|
|-----|---------|---------------|---------------|
|'ate':9 'cat':3 'fat':2,11 'mat':7 'rat':12 'sat':4|	'fat'|	'cat'|	true|


Further, there is the use of setweight (with vector concatenation '&&') to set the weight of different words. When setweight is used, the weight code ('A', 'B', 'C', or 'D') is appended to the word location.

The weighting is used by the ts_rank command to produce a score/ranking.

Further, example below:

```sql
SELECT 
	tsv, tsqry1, tsqry2, 
	tsv @@ (tsqry1 && tsqry2) as exists,
	ts_rank(tsv, (tsqry1 && tsqry2)) as score 
	from (
		SELECT
			setweight(to_tsvector('english', 'a fat cat sat on a mat - it ate a fat rats'),'C') as tsv, 
			to_tsquery('english_nostop', 'fat') AS tsqry1,
			to_tsquery('english_nostop', 'cat') AS tsqry2
	)
```

Output:

|tsv|	tsqry1|	tsqry2|	exists| score|
|-----|---------|---------------|---------------|----|
|'ate':9 'cat':3 'fat':2,11 'mat':7 'rat':12 'sat':4|	'fat'|	'cat'|	true|0.30157593|
