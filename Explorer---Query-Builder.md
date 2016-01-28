# Trust Interface Framework

The goals of the Trust application are as follows:

* to _explore_ the community dataset with the intention of finding _interesting things_
* to create, save and refine _formulas_ that calculate _user scores_
* to review users based on _user scores_ and manually apply _tags_ to them

## Natural language

The Trust FE takes concepts that can _ clearly expressed in everyday language_, converts them to _aggregation pipelines_ and displays the results in _data visualizations._

### Statements



## Stats schema

All stats data objects will be returned 


## Types

### Value

```
name: {
	_t: "value",
    value: [numeric value],
    mean:
    median:
    stdev:
    ...
}
```

### Object


```
theField: {
	_t: "object",
	_target: "[user|section|author|...]",

	... arbitrary values

}
```

### Collection

```
theField: {
	_t: "collection",
	_target: "[user|section|author|...]",
	[
		{
			... individuai entity		
		},
		...
	]
}
```

__Open question__: what is the $group / indexing and macthing behavior into arrays

## Explorer

The Explorer is an interface for people to find things that interest them in the community. The goal is to serve people who may or may not have a specific question they are trying to answer.

### Exploration Dimensions

#### Time params

The time dimension is supported in all exploration pipelines.

```
?start=(time)&end=(time)
```

When omitted, the pipeline should default to "all time": a start time of "0" and an end time in the future.

#### Duration

Stats data objects are computed for durations of time. Datasets of varrying durations can be returned like so:

```
?...&duration=[day|week|month]
```

#### Target

The Target of a query is _what we're measuring by_.  The target of a query is either _total_ or _an entity type_.

```
?...&target=[total|user|asset|section|author]
```

When target == "total", one data packet will be returned for each timeslice between the start and the end dates at the duration granularity specified.

When target == an entity ([user|asset|section|author]), datasets will be returned for each timeslice as with totals, but instead of one data packet per timeslice, you will get _one dataset for each entity active during each of the timeslices._


#### Target Ids (optional)

If you want data for a single entity only, the entity_comment_timeseries_iso pipeline allows you to pass an id.

 
```
?...&target=asset&ids=567ab3dee19ac85217334fc2,567ab3dee19ac85217334fc3
```

Ids are mongo bson ids.

### Examples

[Here are some examples](https://github.com/coralproject/xenia-coral/blob/master/xenia/pipelines.md#timeseries)
 


## State Profile and UI Mappings

The explorer state object is designed to build aggregation pipelines approximately like this.  It also includes information about which graph time to show and how to map fields to each axis. 


```
  explorer: {
      pipeline: [
      		// Required filters:
      		{
      			label: "Start",
      			type: "$match",
      			operator: "$gte",
      			field: "start",
      			valueType: "isoDate"
      		},
      		{
      			label: "End",
      			type: "$match",
      			operator: "$lt",
      			field: "start",
      			valueType: "isoDate"
      		},
      		{
      			label: "Duration",
      			type: "$match",
      			field: "duration",
      			valueType: "string"
      		},
      		{
      			label: "target",
      			type: "$match",
      			field: "duration",
      			valueType: "string"
      		},
      		// Optional
      		{
      			label: "target id",
      			type: "$match",
      			field: "data.target_doc._id",
      			valueType: "string || objectid"
      		}
      		
      		... 	// optional further filtering
      		
      		$match - $gt, $lt, == - any numeric value, or collection item

      		...   // optional $grouping
      		
      		...   // optional sorts
      		
      		...   // limit
      		
      		required, always limit
      		
      		  
      ],
      mode: "line",
      axisMap: {
      	   x: "start", // mapped to the date of the timeslices
      	   y: "data.comments.totals" 
      }
  }

```



