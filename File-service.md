Several endpoints run a special _file service for uploading and downloading file attachments

### Downloading (large) file collections

The file server can return all attached files as a zip or tar.gz archive, but on the-fly packing is not viable for very large file collections.

**2-liner to download attached files sequentially**
```sh
BASE="https://api.npolar.no/dataset/c3db82e3-adfa-413c-9523-5b3fb09708ed/_file" && UUID=`basename ${BASE%/*}` && mkdir -p $UUID && cd $UUID
wget -qO- $BASE | grep -Po '"filename"\s*:\s*"\K([^"]*)' | wget -nc --base=$BASE/ -i-
```

### Check file integrity
All uploaded files have a md5 checksum
```sh
# Run in folder containing the downloaded files
BASE="https://api.npolar.no/dataset/c3db82e3-adfa-413c-9523-5b3fb09708ed/_file" 
wget -qO- $BASE | grep -Po '"md5sum"\s*:\s*"\K([^"]*)' > /tmp/md5
wget -qO- $BASE | grep -Po '"filename"\s*:\s*"\K([^"]*)' > /tmp/filename
paste /tmp/md5 /tmp/filename > md5sums.txt
md5sum -c md5sums.txt

```