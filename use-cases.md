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