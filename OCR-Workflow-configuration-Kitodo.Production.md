Execute project-specific OCR workflows by binding an OCR workflow to a process template.
When a new process is created, the OCR workflow file assigned to the process template is copied to the process folder.

## Configuration

### 1. OCR workflows folder configuration

* Create folder `ocr_workflows` under `/usr/local/kitodo` to use default configuration or replace default path of `directory.ocr.workflow` property value in `kitodo_config.properties` 
* Add OCR workflows with sh file extension to this folder

### 2. Add OCR workflow client authorities to your client

* Navigate to user roles and edit role you want to add the authorities
* Under client authorities search for "OCR workflow" and assign rules to role

### 3. Assign OCR workflow to process template

* Navigates to project and click on "New" -> "New OCR workflow"
* Enter the title of the OCR workflow and select one OCR workflow file which you have stored in the OCR workflows folder
* After saving the OCR workflow you will be redirected to list of all OCR Workflows in Kitodo.Production in tab "OCR Workflows" under projects
* Navigate to "Process templates" under projects and click on edit on the template which you want to link to the previously created "OCR Workflow"
* Under the label "OCR Workflow" select your created "OCR Workflow" by title and save the template