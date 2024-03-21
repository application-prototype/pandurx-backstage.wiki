
Sample JSON log
`{"level":"\u001b[90mdebug\u001b[39m","message":"Processing template:default/example-nodejs-template","plugin":"catalog","service":"pandurx-backstage","timestamp":"2024-03-16T02:19:58.172Z","type":"plugin"}`

Query custom table
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/4942e35b-5798-426b-8554-f0fb444024b2)

code
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/e548dd81-ae9b-4798-a338-e1017e934acd)

Ingestion set up

1. Data collection endpoint

![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/587eb2ef-d5ca-4f5c-b313-2e59b3d33838)
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/77788026-4513-41c0-b5db-6eb411d95357)
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/26a008b9-b069-41c4-b3fa-aab483622c0e)

2. Setting up the Custom table (DCR based)
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/2392d77c-c62d-4d5d-b6e0-f27c4c8a4a27)
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/e43ab715-c968-4316-90e8-b4b63855c770)
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/a2a6b30b-4830-4284-92b1-fb1263b24c93)

Save the sample JSON log provided and drop it into "Schema and transformation"

Keep record of the following information
logsIngestionEndpoint = ingestion endpoint => https://...-sq3g.canadacentral-1.ingest.monitor.azure.com
ruleId = data collection rule id => dcr-...
streamName = custom table name => "Custom-..._CL"

const client = new LogsIngestionClient(logsIngestionEndpoint, credential);
await client.upload(ruleId, streamName, logs);


3. Querying the Custom table
![image](https://github.com/application-prototype/pandurx-backstage/assets/5798645/e5f19709-7e17-439a-9bfd-7836cf2350b0)



