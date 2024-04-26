# Liquibase


## Validate

```shell
cd src/main/resources
export MIGRATION_DIRECTORY=db/changelog
export DATABASE_URL="jdbc:postgresql://localhost:5432/database"

liquibase validate \
  --changelog-file="$MIGRATION_DIRECTORY/db.changelog-master.yml" \
  --url=$DATABASE_URL
```

## Checksums

Check
```shell
cd src/main/resources
export MIGRATION_DIRECTORY=db/changelog
export DATABASE_URL="jdbc:postgresql://localhost:5432/database"
export CHANGESET=<FILE>::<ID>::<AUTHOR>

liquibase calculate-checksum \
  --changelog-file="$MIGRATION_DIRECTORY/db.changelog-master.yml"  \
  --changeset-identifier="$MIGRATION_DIRECTORY/$CHANGESET" \
  --url=$DATABASE_URL"
```

Fix
https://docs.liquibase.com/concepts/changelogs/changeset-checksums.html