# GitHub repository details

Display name: **Video Frame Sampling and Scheduling**

Repository name: `video-frame-sampling-and-scheduling`

Description (paste in About):

An interactive computer-vision pipeline simulator exploring frame skipping, asynchronous processing, worker latency, and scheduling trade-offs.

Topics (enter separately):

`computer-vision simulation opencv asynchronous-processing performance-visualization javascript python`

Website: paste your actual Vercel deployment URL after deploying. A suggested slug is not a reserved or deployed domain.

In About, keep Deployments enabled. Show Releases or Packages only if you use those features.

## Rename after pushing

In the existing GitHub repository, open Settings → General → Repository name. Enter `video-frame-sampling-and-scheduling` and choose Rename. Then, inside your local Git clone:

```powershell
git remote set-url origin https://github.com/SOLANKYYY/video-frame-sampling-and-scheduling.git
python scripts/update_repo_links.py video-frame-sampling-and-scheduling
python scripts/build_standalone.py
git add .
git commit -m "Update repository links after rename"
git push
```

Update the connected repository in Vercel if necessary and check the live Source link. This package has not changed your remote repository.
