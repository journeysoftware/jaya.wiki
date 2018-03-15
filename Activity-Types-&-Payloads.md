# IssuesDevstreamActivity

## Delivery headers
| Header | Description |
| ------ | ----------- |
| `Activity-Type` | Name of the activity type the nudge applies to. |

## Payload
| **Key** | **Value** |
| ------- | --------- |
| issue | using issue key as identifier for now, will need to use UUID |
| activity | identifies which activity type in devstream this nudge applies to |
| feedback | `text` contains the feedback message. `timeline` is an array of arrays containing date strings of a single point in time OR a range. |

## Example delivery

```
 POST /nudges
 Host: localhost:4567
 Activity-Type: issuesDevstreamActivity
 Content-Type: application/json
 {
   "issue": {
     "key": "BITE-1096"
   }
   "activity": "gitCommit",
   "feedback": [
     {
       "text": "Excessive backlog/Overloaded queue/Burnout potential",
       "timeline": [
         ["2017-04-21T14:54:00.000Z", "2017-04-25T14:54:00.000Z"],
         ["2017-04-28T14:54:00.000Z"],
         ...
       ]
     },
     ...
   ]
}```