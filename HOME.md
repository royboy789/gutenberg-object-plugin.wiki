This is the documentation Wiki for the Gutenberg Object Plugin. Welcome.

## Default Output
All blocks, whether core or not run through `CleanFilter` on save, which can be extended for any block.  
When no extended filter is added, by default data for any block _should_ output like:
```
{
	"name": "core/cover",
	"data": {
		...
	}
},
```

* __name__ - this is the name of the block  
* __data__ - this object contains all data (attributes) for the block


## Documentation - Core Blocks 
* [core/paragraph](https://github.com/royboy789/gutenberg-object-plugin/wiki/paragraph)
* [core/cover](https://github.com/royboy789/gutenberg-object-plugin/wiki/cover) 