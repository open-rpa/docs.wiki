## Editing an Agent: Adding Schedules

When editing an agent in OpenIAP Flow, you'll find the "Add schedule" section at the bottom of the agent's configuration page.

![Add Schedule](https://github.com/open-rpa/docs/assets/4155937/5f7603b7-7917-494c-a9e3-bfdc15fd78d5)

### Types of Packages

There are two main types of packages you can schedule for an agent:

1. **Daemon Packages**: 
   - These packages contain code that runs continuously. 
   - Common uses include hosting a webpage or API, or consuming a message queue.
   - Daemon packages start automatically with the agent and are restarted by the agent if the process dies.

2. **Ad hoc Packages** (or non-daemon packages):
   - Function more like batch jobs, running code for a set duration before stopping.
   - Execution is complete once the process stops.
   - These packages can be scheduled to run at specific times using cron syntax.

### Scheduling Ad hoc Packages

- To schedule an ad hoc package, use cron syntax for timing.
- If you're not familiar with cron syntax, tools like [crontab guru](https://crontab.guru) can be very helpful.
- For scheduling at intervals in seconds, you can add a sixth part to the cron schedule.

This flexibility allows for precise control over when and how packages run on your agents, ensuring efficient and timely execution of tasks.
