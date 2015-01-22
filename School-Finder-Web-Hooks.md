There are a number of brodcasted events the school finder fires so that you can integrate and respond to it's state.

Your function name has to be `sfListen(nameOfEcho);

example:
```js
		    function sfListen(say){
		    	switch (say) {
		    		case 'searchSelected':
		    			console.log('* sf echoed: '+say);
		    			break;
		    		case 'subOrgExists':
			  			console.log('* sf echoed: '+say);
		    			break;
		    		default:
		    			console.log('* sf echoed: invalid echo call');
		    	};
		    }
```

The echos are:

```
    subOrgExists - fires when the sub org menu is populated
    searchSelected - fires when an auto completed organization item is clicked on
```

More hooks need to be added and documented