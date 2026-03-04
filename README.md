Files for OpenSSF GUAC webinar
## Setup

1. Start the guac services
    ```bash
    mkdir -p blobstore
    chmod +x blobstore

    docker compose up -d
    ```

2. Download `guacone` binary into `./bin` and make it executable.

3. Install node v20.x and setup GUAC visualizer
    ```bash
    cd guac-visualizer
    yarn install
    yarn dev
    ```

## Demo steps

#### Ingest data:

```bash
./bin/guacone collect files --add-vuln-on-ingest --add-license-on-ingest data/
```

#### Explore GraphQL

Queries are in `queries.gql` file. You can use GraphiQL or any GraphQL client to run the queries.

#### Explore REST API

1. **All dependencies of a package**

    Find out all the dependencies of a package. In this example, we are looking for all the dependencies of

    `pkg:guac/spdx/k8s.gcr.io/kube-controller-manager-v1.24.1`

    ```
    curl --location 'http://127.0.0.1:8081/v0/package/pkg%3Aguac%2Fspdx%2Fk8s.gcr.io%2Fkube-controller-manager-v1.24.1/dependencies' \
    --header 'Accept: application/json'
    ```

2. **Analyse dependencies**

    Answers what are the packages which are critical in the dependency graph. If these packages are vulnerable, then they can impact a large number of other packages.

    ```
    curl --location 'http://127.0.0.1:8081/analysis/dependencies?PageSize=1000&sort=frequency' \
    --header 'Accept: application/json'
    ```

3. **Pending implementation** Contributions welcome!
   - Get vulnerabilities
   - Get dependencies by partial purl


#### Find out the blast radius of a library

1. **Package with multiple Occurrence**
   critical package used by many other packages. If this package is vulnerable, then it can impact a large number of other packages.

    <!--
    pv.id b7fe766a-8408-58dd-a49e-8356fe551867
    tzdata
    -->

    `pkg:deb/debian/tzdata@2021a-1+deb11u3`

    ```
    ./bin/guacone query patch  plan --is-pkg-version-stop false --start-purl pkg:deb/debian/tzdata@2021a-1+deb11u3 --search-depth 2
    ```

2. **Package with single Occurrence**

    `pkg:deb/debian/libc6@2.31-13+deb11u3`

    ```
    ./bin/guacone query patch  plan --is-pkg-version-stop false --start-purl pkg:deb/debian/libc6@2.31-13+deb11u3 --search-depth 2
    ```

#### Explore database

```SQL
SELECT b.origin, pn.type, pn.namespace, pn.name, pv."version", pv."qualifiers", pv."subpath", pv."id"
FROM "bill_of_materials_included_software_packages" as bom
join bill_of_materials b on b."id"=bom."bill_of_materials_id"
join package_versions pv on pv."id"=bom."package_version_id"
join package_names pn on pn."id"=pv."name_id"
AND pn."namespace"!='files'
```