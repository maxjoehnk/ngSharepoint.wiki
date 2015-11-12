# Accessing Lists
There are multiple ways for you to run actions on lists:
* [Caml Query](#caml-query)
* [JSON](#json)
* [Query Object](#query-object)
* [SQL](#sql)

## Caml Query

## JSON
To run a json query on a list, simply execute:
`$spList.getList('LISTNAME').query(json);`
This returns a Promise which resolves with the queried data when the query is finished.

### Select
    var query = {
        "type": "select",
        "list": "LISTNAME", //Only required if you run the query directly on $spList
        "select": ['col1', 'col2'],
        "query": {
            concat: 'and',
            queries: [{
                    comparator: 'equals',
                    column: 'col2',
                    value: 'value'
                }, {
                    concat: 'or',
                    queries: [
                        {
                            comparator: 'includes',
                            column: 'col1',
                            value: 'value'
                        },
                        {
                            comparator: 'less',
                            column: 'col3',
                            value: 5
                        }
                    ]
                }]
            }
        }
    }
    $spList.query(query).then(function(data) {
        //Use the data
    }, function(error) {
        //Handle the error
    });

## Query Object
This is probably the fastest way for smaller queries, but it can get a little bit confusing over longer queries and it does NOT support nesting of where clauses.

### Select
    $spList.select(['col1', 'col2'])
        .from('LISTNAME')
        .where('col').equals('value')
        .then(function(data) {
        //Use the data
    }, function(error) {
        //Handle the error
    });

## SQL