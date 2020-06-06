## Motivation
### AS-IS
* `armada manifests` is required for each site. 
* To enhance armada manifest yaml management, we have introduced `global & site yaml structure`. However, managing a single big manifest has still been a pain. 
![AS-IS Armada Manifest Management](https://github.com/openinfradev/decapod-flow/blob/master/docs/assets/Manifest_Generation_Latest.png)
* All armada manifests have a little differences like IP, secret and so on. It's a big pain point when you write a new manifest because _you don't know which one is suitable for your site_. 
* We need Helm v3 Support, and prefer more generic / kubernetes community friendly toolsets. 

## Kustomize++, Helm Operator, Argo Workflow PoC 
### Goal
* Refactor yaml structure with Kustomize++
  * base manifest
  * function overlays(network, storage, openstack version...)
  * site values 
* Manage Helm release as Kubernetes Object with Helm Operator
* Build a deploy pipeline with Argo Workflow.

_FYI, use kustomize++ because of inline value override._


### Project Code
- [Decapod-flow](https://github.com/openinfradev/decapod-flow)
- [Decapod-yaml](https://github.com/openinfradev/decapod-yaml)


## Retrospective
### Pros
* Non site-specific configurations can be pre-defined such as storage and network.
  * No more Copy & Paste. `Reusable templates`.
* *Increasing visibility* of the site's configuration 
* It is possible to check and debug in real-time the deployment status through `Argo UI`, 
* Declarative Helm Release Object

### Cons 
* Kustomize++ is a PoC project of Airship. We found out it was difficult to sync with Kustomize upstream code. 

### Next step 
* Inline value transformer feature seems to be possible to implements as a  kustomize plugin. 
* So, we decided to develop "kustomize-helm-transformer" as a Kustomize plugin.

