When are editing an agent you will find the "Add schedule" section at the bottom of the page

![add schedule](https://github.com/open-rpa/docs/assets/4155937/5f7603b7-7917-494c-a9e3-bfdc15fd78d5)

There are two types of packages. 
- **Daemon packages**:  has code that runs all the times, typically this would be something exposing a webpage or API or it could be an agent consuming a message queue. These will automatically start when the agent starts. If the package process dies, the agent will automatically try and restart the process.
- **Ad hoc packages**: or simply non-daemon packages, works like a batch job. They run some code, this code can run for any amount of time, but at the end, the process will stop, and the execution is complete. These type of packages can be scheduled to run using a cron syntax. If you are unfamiliar with this syntax, sites like [crontab guru](https://crontab.guru) can be helpful. If you need to specefiy interval in second's you can add a six'th part to the schedule