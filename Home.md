
# Shortcuts

## Linting

```bash
ddev composer lint; ddev composer phpstan;
```

## Delete DDEV Project

```bash
ddev delete --omit-snapshot bld-website;
```

## Snapshots

```bash
ddev snapshot working_before_migration
```


## Database import export

### Export

```bash
mysqldump -u username -p -h host dbname --ignore-table=dbname.sys_history --ignore-table=dbname.sys_log | gzip > backup/2022-05-12-backup-live.sql.gz
```
```bash
typo3cms database:export -c Default -e 'cf_*' -e 'cache_*' -e '[bf]e_sessions' -e sys_log | gzip > ~/backup/2022-05-12-backup-live.sql.gz
```

### Import 

```bash
gzip -d backup-20100910164109.sql.gz
```
```bash
mysql --host=host --user=user -p dbname < 2022-08-11-db-for-dev.sql
```
```bash
ddev import-db --src=2022-09-29-backup-live.sql.gz
```

## Fileadmin import export

```bash
tar -cvz --exclude='*/_processed_/*' --exclude='*/_temp_/*' -f 2023-03-01-fileadmin-live.tar.gz fileadmin/ uploads/;
```

```bash
tar xfvz
```

```bash
gzip -d
```

## Download files from Server

```bash
wget https://user:pw@domain.com/fileadmin/file.tar.gz
```

## SQL 

```bash
SELECT backend_layout, COUNT(backend_layout) as Anzahl, GROUP_CONCAT(uid) as uids FROM `pages` GROUP BY backend_layout;

SELECT ExtractValue(pi_flexform, '//field[@index="switchableControllerActions"]/value') AS ActionValue, COUNT(*) AS Anzahl
FROM `tt_content` WHERE CType='list' AND list_type='news_pi1' AND deleted=0
GROUP BY ActionValue;

SELECT uid, pid, pi_flexform, ExtractValue(pi_flexform, '//field[@index="switchableControllerActions"]/value') AS ActionValue
FROM `tt_content` WHERE CType='list' AND list_type='news_pi1' AND deleted=0;
```

## SOLR

```bash
sudo chmod -R 777 .ddev/solr
```

## Release

git log --since="2025/01/24 21:46:04" --until="2025/02/27 12:18:18" --abbrev-commit --pretty='%ad %s (Commit %h by %an)' \
    --date=short | egrep '(\[FEATURE|BUGFIX|REMOVAL\])+'`