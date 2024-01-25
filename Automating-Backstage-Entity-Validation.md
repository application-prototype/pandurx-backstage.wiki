# install-module -name powershell-yaml
# Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
# http://dbadailystuff.com/a-brief-introduction-to-yaml-in-powershell
# https://gist.github.com/jhochwald/d2915366d233e43056a6b6a6d5623635
$catalog = Invoke-WebRequest "https://raw.githubusercontent.com/application-prototype/pandurx-backstage/main/catalog-info-test.yaml"
#$catalog = '{"entity":{"apiVersion":"backstage.io/v1alpha1","kind":"System","metadata":{"name":"internal-application","title":"title internal application","description":"desc internal application","annotations":{"dev.azure.com/project-repo":"internal application repository","backstage.io/source-location":"url:https://dev.azure.com/pandurx/repo-location"},"tags":["cloud"],"links":[{"url":"https://google.com","title":"internal application"}]},"spec":{"owner":"vikings","type":"website","lifecycle":"production","domain":"certification"}},"location":"url:https://github.com/backstage/backstage/blob/master/catalog-info.yaml"}'

$psYaml = ConvertFrom-Yaml $catalog
$psJson = '{"entity":' + (ConvertTo-Json $psYaml) + ',"location":"url:https://github.com/backstage/backstage/blob/master/catalog-info.yaml" }'
#$psJson = ConvertTo-Json $psYaml

Write-Host "--->" $psYaml "<---"
Write-Host "=====> " $psJson "<====="



Invoke-RestMethod -Uri "https://pandurx-backstage.azurewebsites.net/api/catalog/validate-entity" -Method POST -Body $psJson -ContentType "application/json"