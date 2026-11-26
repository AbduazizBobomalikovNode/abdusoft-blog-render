# abdusoft-blog-render

Render workflow for the videos of [blog.abdusoft.uz](https://blog.abdusoft.uz).

The blog's API queues a video job and starts `.github/workflows/render-video.yml` here with the job id. The workflow checks out the
public blog source ([AbduazizBobomalikovNode/abdusoft-blog](https://github.com/AbduazizBobomalikovNode/abdusoft-blog)), renders the
animation on a GitHub-hosted runner and uploads the result back to the blog. Nothing is stored in this repository and nothing is
uploaded as an artifact; the logs contain stage names, timings and sizes only.

It lives in its own repository on purpose: the token the blog uses to start a render is limited to this repository, so it has no
access to the blog repository or its deploy workflow.

The workflow file is a copy of `packages/motion/render-workflow/render-video.yml` in the blog repository — change it there first.
Setup notes: `docs/video.md` in the blog repository.
