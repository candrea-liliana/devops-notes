
--- 
tags: [kubernetes, container] 
status: learning 
---


# Kubernetes — întrebări
## Ce e un Pod și cum diferă de un container? 
→ [[k8s-pod]]

**Răspuns:**
Un container e imaginea + runtime-ul. Un Pod e unitatea de scheduling — poate avea 1+ containere care împart rețea și storage. K8s nu „pune pe node" un container, pune un Pod. 

**Follow-up posibil:**
„Ce se întâmplă când un container din Pod moare?" 
→ `restartPolicy`, `livenessProbe`, `terminationGracePeriodSeconds` 
→ [[k8s-probes]] 

**Greșeala mea comună:**
confunda `restartPolicy` cu `livenessProbe`. Probe-ul detectează, restartPolicy decide ce se face.
t