Note, see this whole process documented here (for CI/CD): https://github.com/messari/docker-aws-cli-eks-kube

# Steps for adding kubectl to laptop

**1. install aws CLI if you don't already have it**

`$ pip3 install awscli --upgrade --user`

https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html

**2. install aws-iam-authenticator**

`$ brew install aws-iam-authenticator`

read more: https://docs.aws.amazon.com/eks/latest/userguide/install-aws-iam-authenticator.html

**3. install kubectl**

`$ curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl`

read more: https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-on-macos

**4. have an existing kubernetes administrator add your AWS user to the cluster**

`$ kubectl edit -n kube-system configmap/aws-auth`

```
  mapUsers: |
    - userarn: arn:aws:iam::111122223333:user/tbi-aws-account
      username: tbi-aws-account
      groups:
        - system:masters
```

read more: https://stackoverflow.com/questions/50791303/kubectl-error-you-must-be-logged-in-to-the-server-unauthorized-when-accessing

**5. auto generate/configure the `~/.kube/config` file**

`$ aws eks --region us-east-1 update-kubeconfig --name meridian-prod`

**6. install helm (optional)**

(helm keeps state in kubernetes for history of docker images running so you can rollback)

`$ brew install kubernetes-helm`

read more: https://helm.sh/docs/using_helm/#quickstart


