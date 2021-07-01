[[_TOC_]]

#<font color=#CF62A4>**The AKS Challenge**
Bouw je eigen Azure Kubernetes Cluster (AKS), deploy een container vanuit je eigen Azure Container Registry (ACR) en maak je AKS-cluster [Haven Compliant](https://commonground.nl/cms/view/12f73f0d-ae26-4021-ba52-849eef37d11f/de-common-ground-principes/2f6018e6-8003-4960-9024-a3aea4325e32)

##<font color=#59B09E>**1. Spelregels**

Om alles goed te laten verlopen zijn er wel 4 spelregels. Het negeren van deze spelregels zal leiden tot een _fast fail_ ;):

###<font color=#59B09E>1.1 Gebruik de volgende naamconventie

|Type|Naam  |Voorbeeld  |
|--|--|--|
| Resource Group | rg-aks-"_username_" | rg-aks-hamj |
| Storage Account | staks"_username_" | stakshamj  |
| Azure Container Registry (ACR) | arc"_username_" | acrhamj |
| Azure Kubernetes Cluster (AKS) | arc"_username_" | akshamj |
|  |  |  |

###<font color=#59B09E>1.2 Vraag rechten aan via PIM

| PIM Role  | Screenshot |
|--|--|
| Klik [hier](https://portal.azure.com/#blade/Microsoft_Azure_PIMCommon/ActivationMenuBlade/aadgroup/provider/aadgroup) en klik naast de groep<br> PIM_SUB_97_Owner op activate <br><br> _Via PIM kan je tijdelijke verhoogde<br> rechten krijgen._ | ![image.png](/.attachments/image-d4b888ce-9cfc-4ff3-875d-4b162d00f0ec.png) |



###<font color=#59B09E>1.3 Gebruik een [Cloud Shell](https://docs.microsoft.com/en-in/azure/cloud-shell/overview)


| Omschrijving | Screenshot |
|--|--|
| Klink rechtboven op het shell icon in de Azure portal.<br> We gebruik en de Cloud Shell omdat deze standaard<br> alle tools bevat om deze challenge aan te gaan. | ![image.png](/.attachments/image-d7659036-bcb6-4b34-925c-3374a71374d2.png)|
| Vul alle gegevens is zoals in het screenshot,<br> maar vervang hamj met je eigen username.<br> Hiermee wordt gelijk de Resource Group<br> aangemaakt die we voor de rest van de challenge<br> gaan gebruiken. <br><br>_Mocht je al een Cloud Shell hebben, dan kan je deze stap<br> overslaan maar moet je wel zelf een Resource Group<br> aanmaken volgens de naamconventie via: <br>```az group create --location westeurope --name rg-aks-$USERNAME```<br>Of voor de diehards_ -> <font color=grey>clouddrive unmount| ![image.png](/.attachments/image-d3cd1865-09fb-41cf-805c-a692a1f55822.png) |
| Als alles goed is gegaan heb je nu een Resource Group<br> met daarin een Storage Account die gebruikt wordt om je<br> persoonlijke Cloud Shell aan te bieden. | ![image.png](/.attachments/image-0d4d8f4e-6d84-4676-bf67-d00bac220c42.png) |
| We maken gebruik van _Bash_. Alle commando's <br> zullen hier worden "geplakt". Probeer het eens met:<br>```az account list -o table```   | ![image.png](/.attachments/image-d5f36d45-bcda-4811-9e2f-1c116958193a.png) |


###<font color=#59B09E>1.4 Gebruik de volgende 2 variabelen
_(vervang username met je eigen usernamen, bijvoorbeeld hamj)_
```
USERNAME="username"
SUBCRIPTION="f5013222-44c6-4d8d-83a9-8e71d7208c31"
```
De eerste variable zorgt ervoor dat de geleverde commando's voor iedereen hetzelfde zijn maar toch een persoonlijke omgeving kunnen bouwen (je _username_ maakt het uniek). De tweede variable zorgt ervoor dat je ook echt in de Fail Fast Feast Subscription werkt.


##<font color=#59B09E>**2. Omgeving voorbereiden**

Zet twee variabelen (_username_ en _subscription_) en zorg ervoor dat we in de juiste subscription werken:

```
USERNAME="vervang dit voor je eigen username"
```
```
SUBCRIPTION="f5013222-44c6-4d8d-83a9-8e71d7208c31"
az account set --subscription $SUBCRIPTION
```

##<font color=#59B09E>**3. Azure Container Registry ([ACR](https://azure.microsoft.com/en-us/services/container-registry/))**

Creëer een ACR met de basic SKU in je eigen Resource Group met een unieke naam:

```
az acr create -g rg-aks-$USERNAME -n acr$USERNAME --sku Basic --admin-enabled
```
Binnen een paar minuten is er een ACR aangemaakt in je eigen Resource Group en is bereikbaar via een URL die je hier kan vinden:

![image.png](/.attachments/image-029f05d5-bbcd-4d92-9c63-01c85fad9614.png)


##<font color=#59B09E>**3. Azure Kubernetes Cluster ([AKS](https://azure.microsoft.com/nl-nl/services/kubernetes-service/))**

Creëer een AKS-Cluster met 1 node en een managed-identity die gekoppeld wordt aan de eerder gemaakte ACR:

```
az aks create -g rg-aks-$USERNAME\
 --name aks$USERNAME\
 --node-count 1\
 --kubernetes-version 1.18.19 --enable-addons monitoring\
 --enable-managed-identity\
 --generate-ssh-keys\
 --attach-acr acr$USERNAME
```





##<font color=#59B09E>**4. De Challenges**
<font color=#CF62A4>Je kan nu kiezen, ga je voor de Haven compliance infrastructuur challenge (4.1) of voor het publiceren van een container-image uit je eigen private ACR challenge (4.2), of gewoon beide?





###<font color=#59B09E>4.1 De Haven Compliancy challenge

De Haven Compliancy Checker is een binary die kan worden gedownload van de Common Ground site. Deze binary zal een paar checks uitvoeren op je zojuist uitgerolde AKS-cluster en het resultaat daarvan als volgt weergeven:

![image.png](/.attachments/image-86eed308-f5ee-49fd-ad62-215280eb1824.png)

Misschien voelde je hem al aan komen, maar de challenge is om de volgende NO's op YES te krijgen:

![image.png](/.attachments/image-4d16cfe3-f2fc-43c9-af9f-3121df9a100d.png)

Om je een beetje op weg te helpen hier de eerste 5 stappen hoe je dit zelf kan controleren:

> 1. Download versie 8.0 van de Haven [Compliancy Checker](https://haven.commonground.nl/docs/compliancy-checker):
```
wget https://gitlab.com/commonground/haven/haven/-/package_files/10588761/download
```
> 2. Unzip download:
```
unzip download
```
> 3. Voordat we de Haven Compliancy Checker kunnen uitvoeren moeten we eerst de kube config downloaden naar onze Cloud Shell:
```
az aks get-credentials -g rg-aks-$USERNAME --name aks$USERNAME
```
> 4. Deze download een kube config file met daarin alles gegevens om te kunnen verbinden met het AKS-Cluster. Deze config-file zal gebruikt worden de de Haven Compliancy Checker. Zie:
```
cat .kube/config
```
> 5. Nu kunnen we de Haven Compliancy Checker uitvoeren:
```
./haven-v8.0.0-linux-amd64 check
```
> Deze zal alles is goed gaan dezelfde uitkomst geven als hierboven.

<font color=#CF62A4>**Succes met deze challenge. Uiteraard zijn de oplossingen beschikbaar, maar voordat we die geven mogen jullie de komende 30 minuten eerst zelf aan de slag.**








<br>

###<font color=#59B09E>4.2 De Cats and Dogs Challenge
Deze challenge gaat over het creëren van een mini voting webapp met een _fronted_ (website) en _backend_ (database). Deze omgeving ga je creëren op basis van publieke container images die je eerst "privé" gaat maken door deze toe te voegen aan je eigen ACR. Op basis van deze ACR images ga je deze mini voting webapp hosten op je eigen AKS-cluster.

Om je een beetje op weg te helpen hier de eerste stappen:

>Creëer een Dockerfile met daarin de publieke _source_ van de frontend (website):
```
echo FROM mcr.microsoft.com/azuredocs/azure-vote-front:v1 > Dockerfile
```

>Voeg dit publieke image toe aan je eigen ACR:
```
az acr build --image failfastfeast/vote-frontend:v1 --registry acr$USERNAME --file Dockerfile .
```

>Creëer een Dockerfile met daarin de publieke _source_ van de backed (database):
```
echo FROM mcr.microsoft.com/oss/bitnami/redis:6.0.8 > Dockerfile
```

>Voeg dit publieke image toe aan je eigen ACR:
```
az acr build --image failfastfeast/vote-backend:v1 --registry acr$USERNAME --file Dockerfile .
```

> Download de cats and dogs YAML via een git clone:
```
git clone https://github.com/jpvdham/FailFastFeast.git
```

> Verander van directory
```
cd FailFastFeast
```
>Gebruik de geïntegreerde Visual Studio Code om de YAML aan te passen voor je eigen omgeving:
```
code cats-and-dogs.yaml
```


```
kubectl apply -f cats-and-dogs.yaml
```
```
kubectl get service vote-frontend
```





```
```


[Azure DevOps Demo Generator](http://azuredevopsdemogenerator.azurewebsites.net/?TemplateId=77372&Name=AKS)










<!--
#<font color=#CF62A4>5. De oplossingen

##<font color=#CF62A4> AKS Nodes en Availability Zones
Controleer hoeveel nodes je hebt en in welke AZ deze draaien:
```
kubectl get nodes -o custom-columns=NAME:'{.metadata.name}',REGION:'{.metadata.labels.topology\.kubernetes\.io/region}',ZONE:'{metadata.labels.topology\.kubernetes\.io/zone}'
```
Omdat je de bestaande nodepool1 niet meer kan uitbreiden over meerdere Availability Zones (dit moet je opgeven bij creatie) moet je een nieuwe node pool aanmaken (nodepool2):
```
az aks nodepool add -g rg-aks-$USERNAME -n nodepool2 --cluster-name aks$USERNAME --node-count 3 --zones 1 2 3
```
##<font color=#CF62A4> AKS versie upgrade
Om de huidige versie van je gehele Kubernetes cluster te controleren gebruik je:
```
az aks get-upgrades -g rg-aks-$USERNAME -n aks$USERNAME -o table
```
Gebruik het volgende commando om je AKS-cluster minimaal te upgraden naar 1.19.9:
```
az aks upgrade -n aks$USERNAME -g rg-aks-$USERNAME --kubernetes-version 1.19.9
```

Een nieuwe check:
```
./haven-v8.0.0-linux-amd64 check
```
Zal als alles goed is gegaan het volgende resultaat opleveren:

![image.png](/.attachments/image-21af2fe4-a002-4a23-91e9-db35adae4a3e.png)


<IMG  src="https://memegenerator.net/img/instances/85572533.jpg"/>



###<font color=#59B09E>4.2 Cats and Dogs
-->




<!--


echo "FROM hello-world" > ./Dockerfile

az acr build --image sample/hello-world:v1 --registry acr$USERNAME --file Dockerfile .

az acr run --registry acr$USERNAME --cmd '$Registry/sample/hello-world:v1' /dev/null

git clone https://github.com/chadmcrowell/aks-node-docker.git


kubectl get pod
kubectl get ns
kubectl get deploy
kubectl get svc
-->
