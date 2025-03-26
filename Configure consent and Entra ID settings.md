# Configure consent and Entra ID settings

The below steps are required to allow CheckID to locate users for persons that signs in and to Create Temporary Access pass for your users.

# Step 1 - Consent to CheckID application

As a **Global Administrator**, please visit the below url and accept the requested permissions:

https://login.microsoftonline.com/common/adminConsent?client_id=b1c6646a-37c6-4a69-ae96-d6468e2c2a89

![alt text](image.png)

The following permissions are requested:

| Permissions | Reason |
|-|-|
| User.Read.All | Required in order to be able to enumerate and query user accounts in your tenant |
| UserAuthenticationMethod.ReadWrite.All | Required in order to be able to create Temporary Access Pass for the user. |

# Step 2 - Grant access to Custom Security Attributes

| Permissions | Reason |
|-|-|
| CustomSecAttributeAssignment.Read.All | Required only when using Custom Security Attributes for join criteria. Please note that this permission does not actually grant anything unless you specifically give the CheckID service principal the **Attribute assignment reader** directory role in Entra. |
