# Learning IAM, RBAC, and access management - operating through azure portal not az cli!!
> **created a resource group as readers "Rung-b-rback" <- miss spelled :D that the "WHERE" because here everyone who is in group rbac-readers that will be created in next step Entra ID will be able to read this resource group**
> **Created group rbac-readers in entra id ""WHO"**
> **Assigned access control (IAM) inside resource group 'rung-b-rback' to entra id group 'rbac-readers'**
> **Since I am the subscription owner i was getting owner access + reader access (from rbac-readers) membership, so I am creating a user**
> **Creating user test-reader, test-reader@omarabsahoutlook.onmicrosoft.com, and verified test-reader gets reader access through his membership to rbac-readers to read rung-b-rback**

