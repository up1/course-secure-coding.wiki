# Dependency Track
* https://docs.dependencytrack.org/

## 1. Install
```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker compose up -d

$docker compose logs -f
```

Login to system
* http://localhost:8080
  * user=admin
  * password=admin

### Population data
* CWE and SPDX license data
* Initial mirroring of all supported vulnerability datasources (National Vulnerability Database, GitHub Advisories, etc)

## 2. Working with NodeJS and NPM packages
* [Create CycloneDX Software Bill of Materials (SBOM) from Node.js NPM projects](https://github.com/CycloneDX/cyclonedx-node-npm)
```
$npm install --global @cyclonedx/cyclonedx-npm
$cyclonedx-npm -o data.json
```

## 3. Send data.json to Dependency Track API
* [REST API](https://docs.dependencytrack.org/integrations/rest-api/)
* Generate API KEY
  * Administration => Access management => Teams
    * Team name = Administrators
      * Add API Keys
* [CICD](https://docs.dependencytrack.org/usage/cicd/)

```
curl -X "POST" "http://128.199.188.188:8081/api/v1/bom" \
     -H 'Content-Type: multipart/form-data' \
     -H "X-Api-Key: yout-api-key" \
     -F "autoCreate=true" \
     -F "projectName=demo01" \
     -F "projectVersion=1.0" \
     -F "bom=@data.json"
```