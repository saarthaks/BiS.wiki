**Step 0.** Call `npm run develop` in the project folder to test the updates locally.

**Step 1.** Call `gatsby build --prefix-paths` in the project folder to build the static website files that will be uploaded to Stanford's [AFS](https://uit.stanford.edu/service/afs). These files are saved in the project folder's subdirectory, `/public`.

**Step 2.** Follow the directions [here](https://uit.stanford.edu/service/afs/file-transfer) to update the files on AFS. The following steps assume you are using a Mac and connecting to AFS via [Fetch](https://uit.stanford.edu/software/fetch).

**Step 3.** Log onto the host **cardinal.stanford.edu** with your SUNet username and password, make sure to connect via SFTP.

**Step 4.** Navigate to `afs/ir.stanford.edu/group/brainsinsilicon`. The currently published webpages are found in the subdirectory `/WWW`.

**Step 5.** Copy the contents of `/WWW` into a new folder `/www_backup_{mmddyy}`, excluding the massive folders `/WWW/logdumps` and `/WWW/logreports`.

**Step 6.** Copy the contents of your local `/public` folder that contains the newly built webpages into the original `/WWW` folder on AFS, overriding pages with the same name.

**Step 7.** Verify that the updates have been published to the live website!