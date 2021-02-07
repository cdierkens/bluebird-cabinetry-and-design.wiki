# Migrate data from production to development

```
# Skip this step to merge data together  
sanity dataset delete development

sanity dataset export production backup/production

sanity dataset import --replace backup/production/production-export-2021-02-07t16-37-15-160z/ development
```