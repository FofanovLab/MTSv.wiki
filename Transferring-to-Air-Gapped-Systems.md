# Transferring to Air Gapped Systems
## Download and then process on closed system
### Step 1:
Download default databases
```
 mtsv_setup database --path today --thread 8 --download_only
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
 mtsv_setup database --path today --thread 4 --build_only
```

### Step 5:
Create a fm-indices of default partitions
```
mtsv_setup custom_db --path today
```

## Download, process then move to closed system
### Step 1:
Download default databases
```
 mtsv_setup oneclick --path today --thread 8
```

### Step 2:
Physically move the folder "today" to the closed system

### Step 3:
Update paths 
```
mtsv_setup json_update --path today
```
