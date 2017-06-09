Several endpoints run a special _file service for uploading and downloading file attachments

The file server can return all attached files as a zip or tar.gz archive, but on the-fly packing is not viable for very large file collections.

**2-liner to download attached files sequentially**
```sh
BASE="https://api.npolar.no/dataset/c3db82e3-adfa-413c-9523-5b3fb09708ed/_file" && UUID=`basename ${BASE%/*}` && mkdir -p $UUID && cd $UUID
wget -qO- $BASE | grep -Po '"filename"\s*:\s*"\K([^"]*)' | wget -nc --base=$BASE/ -i-
```