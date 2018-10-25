# Step-up Registration Authority

## Design decisions
This chapter will describe certain design decisions and will help developers to get to know the applications more quickly.

### SRAA institution switching
SRAA users are allowed to switch between all available institutions that are known to RA. This effectively updates the institution of the logged in SRAA in the 'SAMLToken'. See this action: `\Surfnet\StepupRa\RaBundle\Controller\SraaController::selectInstitutionAction`

### RAA institution switching
The RAA's also are required to switch between the institutions they are allowed to manage according to the FGA rules (described in greater detail in this [RFC](https://github.com/OpenConext/Stepup-Deploy/wiki/rfc-fine-grained-authorization)). They however are only allowed to switch their institution on the RA Management page. The page where they can appoint RA(A) users. 

To make this possible, an additional institution is stored in the 'SAMLToken' (\Surfnet\StepupRa\RaBundle\Security\Authentication\Token\SamlToken). This is the `raManagementInstitution`. The RaManagement controller actions will use this raManagementInstitution for the 'ra-authority institution' context.