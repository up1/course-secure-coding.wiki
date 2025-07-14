# Dependency Track
* https://docs.dependencytrack.org/

## Install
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

## Working with NodeJS and NPM packages
* [Create CycloneDX Software Bill of Materials (SBOM) from Node.js NPM projects](https://github.com/CycloneDX/cyclonedx-node-npm)
```
$npm install --global @cyclonedx/cyclonedx-npm
$cyclonedx-npm -o data.json
```