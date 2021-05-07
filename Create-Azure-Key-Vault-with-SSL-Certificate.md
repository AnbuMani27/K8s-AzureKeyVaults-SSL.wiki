1. Create **Key Vaults**, using the below steps. Please login into azure using https://portal.azure.com

2. Search for Key Vaults in the search panel.

3. Click add button and select 'Create'

4. Select Subscription, Resource group and All Instance Details(Here given key vault name we are going to use HEML Secrets.yaml) 

5. Then, Click on **Review + Create** to create Key Vaults. Your configuration changes will be validated and then you need to click on 'Create' again to get Key Vaults created.

6. Once, Key Vaults Created Go to Certificates and Select **Generate/Import**.

7. Next, Opened Create a Certificate screen, Here Choose Method(Import), Certificate Name(this name we are going to use HELM Secrets.yaml) and upload your certificate(pfx or crt), then click Create.

8. Next, we need to give the access policy for AKS to Key Vaults.

9. Go to **Access Policy** menu and select + Add Access Policy.

10. Next, opened screen window give the all necessary details as below show image. The Select Principal, you need to select AKS service agentpool name(here, my AKS name KubeHelm, so agent name will created kubehelm-agentpool). Then Cilck Add.
