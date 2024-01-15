Powershell script updating wiki
```
$pat = ''
$header = @{ 'Authorization' = 'Basic ' + [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes(":$($pat)")); 'Version' = 'true'; }



## get all the related work items
$uri = "https://dev.azure.com/pandurx/MVP Demonstration/_apis/git/repositories/Sandbox/pullRequests/8/workitems?api-version=7.1-preview.1"

$response = Invoke-RestMethod -Uri $uri -Method GET -ContentType application/json -Headers $header
$tasks = $response.value
echo "tasks.url: " + $tasks.url

# GET https://dev.azure.com/{organization}/{project}/_apis/git/repositories/{repositoryId}/pullRequests/{pullRequestId}/workitems?api-version=7.1-preview.1
$wikiContent_array = @() # array of wiki content
foreach ($task in $tasks) {
    $wikiContent_array += $task.url
}

$wikiContent_string = $wikiContent_array -join "<br/>"
echo "wikiContent_string: " + $wikiContent_string

## create wiki page
$body = @{ 'content' = $wikiContent_string }

#$uri = "https://dev.azure.com/pandurx/MVP Demonstration/_apis/wiki/wikis/MVP-Demonstration.wiki/pages/5?api-version=7.1-preview.1"
$uri = "https://dev.azure.com/pandurx/MVP Demonstration/_apis/wiki/wikis/MVP-Demonstration.wiki/pages?path=Pandurx Wiki World/Release Notes/Test-Page5&api-version=7.1-preview.1"
$jsonBody = ConvertTo-Json $body
Invoke-RestMethod -Uri $uri -Method PUT -ContentType application/json -Headers $header -Body $jsonBody

# PATCH https://dev.azure.com/{organization}/{project}/_apis/wiki/wikis/{wikiIdentifier}/pages/{id}?api-version=7.1-preview.1
# PUT https://dev.azure.com/{organization}/{project}/_apis/wiki/wikis/{wikiIdentifier}/pages?path={path}&api-version=7.1-preview.1

```