# Transferring to Air Gapped Systems
## Download and then process on closed system
### Step 1:
Download default databases
```
 mtsv_setup database --path today --thread 8 --download_only --includedb "Complete Genome" genbank
```
### Step 2:
Physically move the folder "today" to the closed system

### Step 3:
Update paths 
```
mtsv_setup json_update --path today
```

### Step 4:
Create local datastore on the closed system
```
 mtsv_setup database --path today --thread 4 --build_only --includedb "Complete Genome" genbank
```

### Step 5:

```
mtsv_setup custom_db --path today --thread 2 --partition 1396 1392 1396,1392 --customdb "Complete Genome"
```

## Download, process then move to closed system
### Step 1:
Download default databases
```
 mtsv_setup database --path today --thread 8 --download_only --includedb "Complete Genome" genbank
```

### Step 2:
Create local datastore on the closed system
```
 mtsv_setup database --path today --thread 4 --build_only --includedb "Complete Genome" genbank
```
### Step 3:

```
mtsv_setup custom_db --path today --thread 2 --partition 1396 1392 1396,1392 --customdb "Complete Genome"
```
### Step 4:
Physically move the folder "today" to the closed system

### Step 5:
Update paths 
```
mtsv_setup json_update --path today
```
