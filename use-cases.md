
### use case diagram

(created with [asciiflow](http://asciiflow.com/))

```
                       +----------------------------+
                       |                            |
                       |                            |
  project lead  +-------------> init project        |
                |      |             +              |
                |      |             |              |
                |      |             v              |
                +------------>  configure project   |
                       |                            |
                       |                            |
                       |                            |
                       |                            |
project member  +------------>  commit code         |
                |      |             +              |
                |      |             |              |
                |      |             v              |
                +------------>  mark commit for     |
                       |        batch processing    |
                       |             +              |
                       |             |              |
                       |             |              |
                       |             v              |
     ci runner  +------------>  run pipeline        |
                       |                            |
                       |                            |
                       +----------------------------+
```