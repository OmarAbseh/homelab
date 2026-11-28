# Container image security with Trivy

Scanning the web-app's container image for known vulnerabilities and remediating by moving to a smaller, hardened base image.

## What I did

The `web-app` workload originally ran the default `nginx` image. I scanned it with Trivy and it reported **124 High and Critical CVEs**. Most of them came from the large Debian base image that the default `nginx` tag is built on, not from nginx itself.

I switched the deployment to `nginx:alpine`, which is built on the much smaller Alpine Linux base, and re-scanned. The High and Critical count dropped to **3**. I then redeployed the workload on the new image.

The change is in the repo: see `kubernetes/web-app/deployment.yaml` (`image: nginx:alpine`) and commit `2e98adf`.

## Why this works

A container image includes its whole base operating system, so most image CVEs come from OS packages you are not even using, not from the application. A minimal base image (Alpine) ships far fewer packages, so there is far less to be vulnerable. Same nginx, much smaller attack surface.

## How to reproduce

```bash
# scan the default image
trivy image --severity HIGH,CRITICAL nginx:latest

# scan the hardened image
trivy image --severity HIGH,CRITICAL nginx:alpine

# the alpine image reports dramatically fewer High/Critical findings
```

## What this taught me

- Image choice is a security decision, not just a size decision.
- Scan before you ship, and scan again after you change the base.
- The fix is often "use a smaller base," before anything more complex.

## Next

Wire a Trivy scan into a CI step so an image with High/Critical CVEs fails the build, the same gating idea I use in my CloudNova project.
