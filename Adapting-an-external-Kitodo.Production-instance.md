If do **not** wish to run the built-in [Kitodo.Production container](https://github.com/slub/kitodo-production-docker) instance (by omitting `with-kitodo-production` in `$COMPOSE_PROFILES`), you may instead want to set up an **external** Kitodo.Production server to interoperate with the OCR-D Manager. This is how.

You may not need all [OCR-D specific extensions](https://github.com/markusweigelt/kitodo-production/tree/ocrd-main) ([currently](https://github.com/slub/kitodo-production-docker/tree/b993910fc29588d03189ff3c5ab9bf951a023984), only a new tab in the project tab for configuring OCR workflow files). 

At the very least, you must [install](https://github.com/slub/kitodo-production-docker/blob/e4bb52c10f64bb4a61e97b0aa402a6b428359b2c/startup.sh#L58) the [actual scripts](https://github.com/slub/ocrd_kitodo/tree/main/_resources/kitodo/data/scripts) for OCR-D specific OCR script tasks, and some SSH keys.

If you just run…

    make prepare

…you will also be instructed to do so. 

<details><summary>see output</summary>
<p>

```sh
mkdir -p kitodo/.ssh/
ssh-keygen -t rsa -q -f kitodo/.ssh/id_rsa -P '' -C 'Kitodo.Production key'
	You should now install the private key kitodo/.ssh/id_rsa
	to your own Kitodo.Production instance,
	or conversely, install the existing public key ~/.ssh/id_rsa.pub
	of your own Kitodo.Production instance
	to ./ocrd/manager/.ssh/authorized_keys.
mkdir -p ocrd/manager/.ssh/
cp kitodo/.ssh/id_rsa.pub ocrd/manager/.ssh/authorized_keys
ssh-keygen -t rsa -q -f ocrd/manager/.ssh/id_rsa -P '' -C 'OCR-D manager key'
mkdir -p ocrd/controller/.ssh/
cp ocrd/manager/.ssh/id_rsa.pub ocrd/controller/.ssh/authorized_keys
mkdir -p kitodo/data/metadata/
mkdir -p kitodo/overwrites/
cp -r ./_resources/kitodo/data kitodo/overwrites/data
mkdir -p kitodo/overwrites/data/ocr_workflows/
cp ./_modules/ocrd_manager/ocr-workflow-default.sh kitodo/overwrites/data/ocr_workflows/
	You should now copy kitodo/overwrites/data/scripts
	to your own Kitodo.Production instance
	(typically under /usr/local/kitodo).
```

</p></details>

For example (assuming your Kitodo instance's local username is `tomcat`):

    scp -r kitodo/overwrites/data/scripts tomcat@kitodo-server:/usr/local/kitodo
    scp tomcat@kitodo-server:.ssh/id_rsa.pub ocrd/manager/.ssh/authorized_keys

These scripts make reference to the `$OCRD_MANAGER` variable, which points to the OCR-D Manager instance (address:port). Make sure you export/set this variable appropriately for the Kitodo instance. For example:

    echo 'export OCRD_MANAGER=ocrd-server:9022 >> ~/.bashrc' | ssh tomcat@kitodo-server

Then restart the Kitodo.Production server.