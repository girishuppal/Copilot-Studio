# Copilot Studio CLI

Microsoft.Agent.Hosting.Cli installs as msagent

> Install the CLI <br/>
> `dotnet tool install --global Microsoft.Agents.Hosting.Cli --prerelease`

> Update the existing CLI <br/>
> `dotnet tool update --global Microsoft.Agents.Hosting.Cli --prerelease`

> Get Agent CLI version details <br/>
> `msagent --version`

> Run Authentication login <br/>
> `msagent auth login`

> Login with tenant detail <br/>
> `msagent auth login --account 'girish@girishemail.com' --tenant '<tenant-id>' --cloud prod`

> Inspect Authentication status <br/>
> `msagent auth status`

> Use the environment list <br/>
> `msagent env list`

> Select corresponding environment <br/>
> `msagent env select '<development-environment-id>'`

> Authentication logout
> `msagent auth logout`

> Create Agent
> `msagent agent create --agent-type MCSAgent --agent-name 'F1 Agent' --schema-name contoso_visitorGuide --description 'Answers questions related to F1 sport' --initial-prompt 'Help new users understand about F1 sport, histories and drivers. Dont include information before year 2000' --environment-id '<dev-environment-id>' --project 'C:\Girish\F1Agent'`
