## 1.  Single Task Role
* Enable TensorBoard in `Tools` section
* Check the injection by pressing the `Edit YAML` button
  * Check the port injection
  * Check commands injection
  * Check extras injection
* Edit the extra field of job YAML and check if commands injection changed automatically
* Submit the job and check TensorBoard page on job-detail page

## 2. Multiple Task Roles
* Enable TensorBoard in `Tools` section
* Don't mount `/mnt/tensorboard` in `Data` section and check if the warning is issued
* Mount `/mnt/tensorboard` in `Data` section and check if the warning is disappeared
* Check the injection by pressing the `Edit YAML` button
  * Check the port injection
  * Check commands injection
  * Check extras injection
* Edit the extra field of job YAML and check if commands injection changed automatically
* Submit the job and check TensorBoard page on job-detail page
