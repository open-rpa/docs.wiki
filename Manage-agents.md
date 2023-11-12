# Types of Agents in OpenIAP Flow

An `Agent` in OpenIAP Flow is responsible for executing one or more `Packages`. There are several types of agents:

- `Dockerimage` as part of the OpenIAP Flow installation, typically a cloud-hosted image managed through OpenIAP Flow.
- `Nodeagent daemon` installed as a background daemon on macOS and Linux, or as a Windows Service on Windows.
- `Assistant` an application run by an end user, which can auto-start on user login. Users can initiate ad-hoc jobs and track scheduled jobs through the Assistant's UI.

You can [scheduling packages](scheduling-packages) on any of the above agents on the add/edit agent page in OpenIAP flow

## Starting a Cloud-Hosted Agent

To launch a cloud-hosted agent:

1. In the main menu, click `Agents`.
2. Then click the `Add agent` button.

![Add agent](https://github.com/open-rpa/docs/assets/4155937/55b78d71-62a2-4a2f-a8f5-5e17f96c76cf)

You'll encounter two main sections: agent configuration and settings.

### Agent Configuration

![Agent Configuration](https://github.com/open-rpa/docs/assets/4155937/94098d77-4ab8-4706-80de-e41fa06c19c3)

- **Name**: The displayed name in the agents list.
- **Slug**: A unique name for the agent, used in URLs for web interfaces or REST APIs.
- **Image**: The Docker image for the agent, containing a template for behaviors. Changing the image affects only the base image, not other settings.
- **Plan**: Defines resource allocation and runtime limits for the agent. Selection of different plans is possible based on purchased options.

### Settings

- **Environment**: Global settings for both the agent runner and all packages on the agent. This is pre-filled based on the selected image.
- **Options**: Up to three options based on permissions. Changes require restarting the agent.
  - **Autostart**: Automatically enabled for paid plans. Admins can enable this for free plans in certain scenarios.
  - **Webserver**: Indicates if the agent can host a web server, usually on port 3000.
  - **Sleep**: Overrides the image entry point for troubleshooting or manual entry point execution.
- **Timezone**: Sets the global timezone for the agent.
- **Run as**: Determines the user identity for running the agent and its packages.

Once you run the agent, OpenIAP Flow will download the Docker image and start it based on your specifications.

![Agent Pending](https://github.com/open-rpa/docs/assets/4155937/577233e8-64c8-442f-9e50-81e6d7e5ce7a)

After 30 to 60 seconds, your agent should start. You can monitor CPU and memory usage and access console output via the `Logs` button.

![Agent Running](https://github.com/open-rpa/docs/assets/4155937/e251175f-af5c-4acb-987d-ebef241a798c)

## Scheduling Packages

By default, an agent listens for ad hoc job instructions. For scheduling packages, refer to the [scheduling packages](scheduling-packages) section.
