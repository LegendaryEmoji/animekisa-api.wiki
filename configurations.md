## Information

Everything related to configurations is here.

### Pre-defined

Configurations file: config.js (located at the root)

All endpoints returns object with 2 properties, `statusCode` & `message`. `statusCode` has the status code (depends on the results), `message` has the main data (scraped data). `message` can be an array or an object.

`cache`: Boolean - Whenever you want to enable caching or not, enabling will increase your response time & resources usage!  
`cacheLifeTime`: Number - For much time, you want to store data in cache, Advised: 5 minutes - 1 hour, it also depends on your device (resources). By default, its 1 minute. Feel free to put your custom time! time is in milliseconds, 60 * 1000 -> 60000, 60000 is 60 seconds in milliseconds aka 1 minute.  
`port`: Number - Server port, default is 8080, localhost:8080. self-explanatory.  
`logger`: Boolean - Whenever to turn on the logger of [Fastify](https://www.fastify.io/docs/latest/Reference/Logging/), turned on by default.  
`BASE_URL`: String - If AnimeKisa changed their base url for some reason (e.g. animekisa.tv -> animekisa.xyz), you can put the new one in this property, it should work after that, if the base url is the only thing that is changed (e.g. they can also redesign the whole website). Avoid messing with this property unless you know what you are doing.  
`messages`: Object - Messages of root, error, no page found. All messages has default values.  
`messages.noPageFound`: String - If unable to find the page requested by the client, 404 page in short.  
`messages.errorPage`: String - If something went wrong while processing the client request, error page.  
`messages.defaultPage`: String - The root of the server, setting this to `null` results into using the `endpoints` property (it shows all endpoints information). By default, its set to `null`.  
`endpoints`: Object - All endpoints data, show-case, not the actual main structure for verifying or other. Its for `defaultPage` (root page).  
`endpoints./`: Object - The root, GET method only, no query options, [200] status code.  
`endpoints./latest`: Object - Get the latest updates, GET method only, pageNumber (Boolean, specific page to scrape) & dub (Boolean, whenever to get only the dubbed updates.), [200, 204] status codes.  
`endpoints./popular`: Object - Get the popular animations, Get method only, pageNumber (Boolean, specific page to scrape) & dub (Boolean, whenever to get the popular dubbed animations list) & all (Boolean, all time list [true] or weekly list [false]), [200, 204] status codes.  
`endpoints./information`: Object - Get information about a specific animation, Get method only, base (String, animation base to scrape information, required), [404, 200] status codes.  
`endpoints./anime`: Object - Get all animations list that are in AnimeKisa, Get method only, [200] status code.  

`200`: statusCode - Everything is OK, successfully scraped the data.  
`204`: statusCode - Unable to scrape the data, does not exists or some kind of error. Nothing wrongs from the client.  
`404`: statusCode - Invalid or does not exists.  
`500`: statusCode - something went wrong from the client side, scraping error or other.  

### Changing the source code

You need to have decent understanding of JavaScript (& Node.js) to change anything in the source code since its very difficult to troubleshoot.

For error, no page, root & routes handler, check API.js.  
For other endpoints such as popular, check in routes folder located at the src folder that can be found in the root directory.  
For changing the critical code, check utils.js, it has all the functions that are being used.  
For cache related, check cache.js (be careful with this one, one mistake and you can ruin your whole device memory.)  

If you are having problems with debugging, try asking for help in support server or making an issue.