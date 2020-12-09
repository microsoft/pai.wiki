When new version is going to be released, the following contents need to updated:

* `README.md`
  - version name
  - release note link
* `RELEASE_NOTE.md`
  - add release note for new release
* `version/PAI.VERSION`
  - version name
* `docs/manual/cluster-admin/installation-guide.md`
  - branch_name
  - docker_image_tag
  - git clone source code branch
* `docs_zh_CN/manual/cluster-admin/installation-guide.md`
  - branch_name
  - docker_image_tag
  - source code branch
* `contrib/kubespray/config/config.yaml`
  - branch_name
  - docker_image_tag 

 You can refer to [PR for release v1.4.0](https://github.com/microsoft/pai/pull/5133/files#diff-b335630551682c19a781afebcf4d07bf978fb1f8ac04c6bf87428ed5106870f5R6) for part of the information. 