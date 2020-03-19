## First Steps
Before you use any of these tutorials, follow the instructions in **Configuration** to set up the project.

### Upload File Synchronously to Adobe Experience Platform
```
Importer importer = new Importer();
importer.uploadFileSync("file.json", "datasetid");
```

### Upload File Asynchronously to Adobe Experience Platform
```
Importer importer = new Importer();
importer.uploadFile("file.json", "datasetid");
```

### Create, Build, and Send Batch Manually
```
Importer importer = new Importer();
String batchId = importer.createBatch("datasetId");
importer.addFileToBatch("batchId", "file1.json");
importer.addFileToBatch("batchId", "file2.json");
importer.closeBatch("batchId");
```

### Retrieve Batch Status
```
Importer importer = new Importer();
String status = importer.getBatchStatus("batchId");
```
