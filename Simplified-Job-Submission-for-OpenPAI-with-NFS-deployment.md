As an open platform, OpenPAI has been designed to support user to use any storage they are currently using as the AI training storage. Given more and more community users who are currently using NFS request OpenPAI to provide NFS integration support guidance and samples. Starting from [v0.11.0](https://github.com/Microsoft/pai/issues/2207), OpenPAI provides a team wise NFS storage usage scenario for user to reference.

The team wise NFS storage scenario sample implementation are composed with 2 plug-ins and a cmdline tool. You are able to enable them follow the OpenPAI plugin install guide.

## User Scenario and Architect Diagram
* PAI supports to set up multiple NFS as storage;
* PAI admin can set up users default and accessible storage;
* Storage between different teams can be isolated through settings;

Each team can use their own storage, which makes the data more isolated managed per project/team. Another advantage brings by this storage isolation is: one stoage pressure won't affect the other storage, which brings more stability to the entire OpenPAI deployment.
![image](https://user-images.githubusercontent.com/39592018/55301599-0e083500-5470-11e9-9d47-5e0cd076099d.png)

After per team NFS set up, if user use the NFS submission job template, they will be by default bind with the work/data/job folders.
![image](https://user-images.githubusercontent.com/39592018/55301731-9edf1080-5470-11e9-87c8-ae6089e3c023.png)


## How to

### NFS Set up how-to
_more details refer to [#2204](https://github.com/Microsoft/pai/issues/2204)_

**Prerequisites**:
* Set up nfs server, e.g: 10.0.0.1:/share/teamA with settings: (rw, sync, no_root_squash)
* Start PAI dev-box

**Steps**:
1. In dev-box, go to pai/contrib/storage_plugin, install jsonschema

`pip install jsonschema`

2. Create server config:

`python storagectl.py server set teamA 10.0.0.1 /share/teamA --sharedfolders data --privatefolders users`

3. Create user config:

`python storagectl.py user setdefault user1 teamA`

4. Go to nfs server, check if /share/teamA/data and /share/teamA/users/user1 folder was created

### Job Submission Template Set up how-to
_more details refer to [#2238](https://github.com/Microsoft/pai/issues/2238)_
1. Config the service-configuration.yaml according to https://github.com/Microsoft/pai/tree/master/contrib/submit-nfs-job#install with uri: https://gerhut.github.io/store/simple-nfs-job.js
2. Restart webportal service
3. Validate that there is a *Submit NFS Job* item in the plugin menu.

![image](https://user-images.githubusercontent.com/39592018/55299950-f0cf6880-5467-11e9-9927-e9fbdcf43149.png)

4. The precondition for using the NFS job template is NFS storage has been set up to the OpenPAI deployment. If your Admin has not yet set this up, submission will be disabled.

![image](https://user-images.githubusercontent.com/39592018/55300116-aac6d480-5468-11e9-99b2-096c9fef0545.png)

### Job Submission how-to
3 out of box sample job types are supported in the Submit NFS Job plugin:
* Tensorflow r1.4.0 (Single node) 
* Tensorflow r1.4.0 (Distributed) 
* And, Simple NFS Job (with no pre-installed framework packages)
![image](https://user-images.githubusercontent.com/39592018/55313345-212ffa80-549a-11e9-930a-d33fbe1de6b3.png)

All these 3 job templates had leverage the NFS set up in the first sections, which had bind a dedicated NFS storage to each user. When writing the command for running jobs, user can make the assumption that they can directly work with the following 3 folders as if they are working with the NFS dedicated folder:
* the `/work` folder to save their own codes and model
* the `/data` folder to upload their data, or use team shared data directly
* the `/job` folder to save the job related information like logs and checkpoints.
A sample command usage also been provided for each job template, user can customize their own command follow the sample. If this simplified job template does not match the user's need, they are always able to switch to the traditional job submission page by click on the **Advanced** button in the bottom right corner. 
![image](https://user-images.githubusercontent.com/39592018/55315561-204d9780-549f-11e9-8f6b-12c8755b9ab7.png)