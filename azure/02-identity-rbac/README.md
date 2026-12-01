# Learning IAM, RBAC, and access management - operating through azure portal not az cli!!
> **created a resource group as readers "Rung-b-rback" <- miss spelled :D that the "WHERE" because here everyone who is in group rbac-readers that will be created in next step Entra ID will be able to read this resource group**
> **Created group rbac-readers in entra id ""WHO"**
> **Giving group rbac-readers a read only role(view, no changes) "WHAT"**
> **Assigned access control (IAM) inside resource group 'rung-b-rback' to entra id group 'rbac-readers'**
> **Since I am the subscription owner i was getting owner access + reader access (from rbac-readers) membership, so I am creating a user**
> **Creating user test-reader, test-reader@omarabsahoutlook.onmicrosoft.com, and verified test-reader gets reader access through his membership to rbac-readers to read rung-b-rback**
> **Created a custom-role "Reader-no-keyvault", where I cloned the Reader role and modified the JSON by adding in NotActions{}, Microsoft.KeyVault/star/reader. which provokes reading keyvault content from members who got assigned this role**
> **While testing the Acess Control(IAM), and checking current role assignments, USER 'test-reader' was assigner a "Reader" role assosiated with group 'rbac-readers' and the custom 'Reader-no-keyvault' Role, since RBAC is additive, test-reader user can still see keyvault content and read it.**

