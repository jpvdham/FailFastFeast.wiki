[[_TOC_]]

#<font color=#CF62A4>**The AKS Challenge**
Bouw je eigen Azure Kubernetes Cluster (AKS), maak je AKS-cluster [Haven Compliant](https://commonground.nl/cms/view/12f73f0d-ae26-4021-ba52-849eef37d11f/de-common-ground-principes/2f6018e6-8003-4960-9024-a3aea4325e32) en/of deploy een webapplicatie vanuit je eigen Azure Container Registry (ACR). Tijdens deze challenge ga je gebruik maken van de [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/get-started-with-azure-cli) en [Kubectl](https://kubernetes.io/docs/reference/kubectl/overview/)binnen een [Cloud Shell](https://docs.microsoft.com/en-in/azure/cloud-shell/overview).

##<font color=#59B09E>**1. Spelregels**

Om alles goed te laten verlopen zijn er wel 4 spelregels. Het negeren van deze spelregels zal hoogstwaarschijnlijk leiden tot een _fast fail_, maar zeker tot het vervallen van enige garantie en support ;).

###<font color=#59B09E>1.1 Gebruik de volgende naamconventie

|Type|Naam  |Voorbeeld  |
|--|--|--|
| Resource Group | rg-aks-"_username_" | rg-aks-hamj |
| Storage Account | staks"_username_" | stakshamj  |
| Azure Container Registry (ACR) | acr"_username_" | acrhamj |
| Azure Kubernetes Cluster (AKS) | aks"_username_" | akshamj |
Maar naamconventies zijn zo saai, mag ik hier van afwijken? Zeker, maar de meeste commando's zullen dan standaard niet meer werken. Je zal dan zelf de commando's moeten aanpassen.


###<font color=#59B09E>1.2 Vraag Owner rechten aan via PIM op de _[097-failfastfeast-nonprod](https://portal.azure.com/#@wigo4it.nl/resource/subscriptions/f5013222-44c6-4d8d-83a9-8e71d7208c31/overview)_ Subscription
Rechten aanvragen? Wie gaat dat goedkeuren dan? Nou, Azure zelf. PIM (Privileged Identity Management) is gebaseerd op Just in Time (JIT) toegang. In NONPROD mag je zelf deze rechten tijdelijk activeren (max 12 uur).
| PIM Role  | Screenshot |
|--|--|
| Klik [hier](https://portal.azure.com/#blade/Microsoft_Azure_PIMCommon/ActivationMenuBlade/aadgroup/provider/aadgroup) en klik naast de groep<br> PIM_SUB_97_Owner op activate <br><br> _Via PIM kan je tijdelijke verhoogde<br> rechten krijgen._ | ![image.png](/.attachments/image-d4b888ce-9cfc-4ff3-875d-4b162d00f0ec.png) |


###<font color=#59B09E>1.3 Gebruik een [Cloud Shell](https://docs.microsoft.com/en-in/azure/cloud-shell/overview)

We gebruik en de Cloud Shell omdat deze standaard alle tools (az cli, kubectl en code) bevat om deze challenge aan te gaan.

_Mocht je al een Cloud Shell hebben en je bent hier **niet** aan gehecht open dan je Cloud Shell en run: ```clouddrive unmount``` Dit commando zal je Cloud Shel resetten en kan je de stappen hieronder volgen. Indien je wel gehecht bent aan je Cloud Shell, maak dan zelf een Resource Group aan volgens de naamconventie via: ```az group create --location westeurope --name rg-aks-$USERNAME```_ <br> 

_Mocht je toch gebruik willen maken van een eigen shell, zorg er dan voor dat je de laatste versie van [az cli](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) heb geïnstalleerd en dan via ```az aks install-cli``` kubectl toevoegt._


Maak een Cloud Shell aan (duurt ongeveer 2 minuten):
| Omschrijving | Screenshot |
|--|--|
| Ga naar https://shell.azure.com en kies voor Bash|![image.png](/.attachments/image-6275a522-70e4-4e69-8d14-7501ebc5172a.png)|
| Kies bij subscription voor 097-failfast-nonprod<br> en klik op _Show advanced settings_.| ![image.png](/.attachments/image-96c40f90-e6be-457e-918b-af62a5e1ee08.png)|
| Vul alle gegevens is zoals in het screenshot,<br> maar vervang _hamj_ met je eigen username.<br> <br> Bij het aanmaken van je Storage Account wordt gelijk<br> de Resource Group aangemaakt die we voor de rest van de<br> challenge gaan gebruiken. <br>| ![image.png](/.attachments/image-d3cd1865-09fb-41cf-805c-a692a1f55822.png) |
| Als alles goed is gegaan heb je nu een Resource Group<br> met daarin een Storage Account die gebruikt wordt om je<br> persoonlijke Cloud Shell aan te bieden. | ![image.png](/.attachments/image-0d4d8f4e-6d84-4676-bf67-d00bac220c42.png) |
| We maken gebruik van _Bash_. Alle commando's <br> zullen hier worden "geplakt". Probeer het eens met:<br>```az account list -o table```   | ![image.png](/.attachments/image-d5f36d45-bcda-4811-9e2f-1c116958193a.png) |


###<font color=#59B09E>1.4 Gebruik de volgende 2 variabelen
Variabelen, dat klinkt ingewikkeld en Dev-achting. Nou dat valt wel mee. Op deze manier maak je het nu een klein beetje ingewikkelder, maar daarna een stuk eenvoudiger. Door eenmalig twee waardes vast te leggen kan je code maken die iedereen kan gebruiken en er toch voor zorgen dat iedereen een unieke omgeving kan opbouwen in de juiste subscription (onderstaande **niet** uitvoeren, dat doen we bij punt 2). Voorbeeld:

```
USERNAME="vervang dit voor je eigen username"
SUBCRIPTION="f5013222-44c6-4d8d-83a9-8e71d7208c31"
```
De eerste variabele zorgt ervoor dat de geleverde commando's voor iedereen hetzelfde zijn maar toch een persoonlijke omgeving oplevert (je _username_ maakt het uniek). De tweede variabele zorgt ervoor dat je ook echt in de 097-failfastfeast-nonprod Subscription werkt.


##<font color=#59B09E>**2. Omgeving voorbereiden**
Okay genoeg spelregels, nu gaan we echt beginnen. Alle commando's die je hieronder gaat tegenkomen kopieer je en plak je dan in je Cloud Shell. Voorbeeld:

![AKSChallenge.gif](/.attachments/AKSChallenge-8c9d05d4-7b52-4a66-a91d-ab7036b9278d.gif =1000x)

###<font color=#59B09E>**2.1 Variabelen**

Zet twee variabelen (_username_ en _subscription_) en zorg ervoor dat we in de juiste subscription werken
```
USERNAME="vervang dit voor je eigen username"
```
```
SUBCRIPTION="f5013222-44c6-4d8d-83a9-8e71d7208c31"
az account set --subscription $SUBCRIPTION
```

###<font color=#59B09E>**2.2 Azure Container Registry ([ACR](https://azure.microsoft.com/en-us/services/container-registry/))**
>Waarom ACR? --> Bouw, bewaar, beveilig, scan, repliceer en beheer container images met een volledige door Azure beheerde en geo-repliceerde omgeving.

Creëer een ACR met de basic [SKU](https://en.wikipedia.org/wiki/Stock_keeping_unit) in je eigen Resource Group met een unieke naam.


```
az acr create -g rg-aks-$USERNAME -n acr$USERNAME --sku Basic --admin-enabled
```
Binnen een minuutje is er een ACR aangemaakt in je eigen Resource Group en is bereikbaar via een URL die je hier kan vinden:

![image.png](/.attachments/image-029f05d5-bbcd-4d92-9c63-01c85fad9614.png)

Of gebruik de az cli als een echte pro: ```az acr list -o table```


###<font color=#59B09E>**2.3 Azure Kubernetes Cluster ([AKS](https://azure.microsoft.com/nl-nl/services/kubernetes-service/))**
>Waarom AKS --> Implementeer en beheer containertoepassingen eenvoudiger met een volledig beheerde Kubernetes-service. Azure Kubernetes Service (AKS) biedt serverloze Kubernetes, een geïntegreerde ervaring voor continue integratie en continue levering (CI/CD), en beveiliging en governance op bedrijfsniveau. Verenig uw ontwikkelingsteam en operationele team op één platform om snel en met vertrouwen toepassingen te bouwen, te leveren en te schalen.

Creëer een AKS-Cluster met één node en een managed-identity die gekoppeld wordt aan de eerder aangemaakte ACR:

```
az aks create -g rg-aks-$USERNAME\
 --name aks$USERNAME\
 --node-count 1\
 --kubernetes-version 1.18.19\
 --enable-addons monitoring\
 --enable-managed-identity\
 --generate-ssh-keys\
 --attach-acr acr$USERNAME
```
Ja, dat duurt toch best wel lang, misschien een mooi moment voor een bak koffie of thee.

Na ongveer 5 min zou het AKS-Cluster er moeten zijn. Laten we even controleren of alles werkt zoals we verwachten m.b.v. verschillende kubectl commando's:


```
kubectl get ns
kubectl get svc
```

Als het goed is geven de bovenstaande commando's een foutmelding (_error: You must be logged in to the server (the server has asked for the client to provide credentials)_ Dat klopt helemaal. Je moet eerst de AKS credentials ophalen om vanaf je Cloud Shell te kunnen verbinden met je AKS-Cluster:
```
az aks get-credentials -g rg-aks-$USERNAME --name aks$USERNAME
```
Deze download een kube config file met daarin alles gegevens om te kunnen verbinden met het AKS-Cluster. 
```
cat .kube/config
```



**Mooi, je hebt nu de basis ingericht. Nu kan de echte Challenge beginnen.**

<IMG  src="https://s3.amazonaws.com/media.eremedia.com/wp-content/uploads/2018/06/15130245/Failure-learning-mistakes-700x467.jpg"  alt="Fail Fast and Take the Heat Out of Failure – TLNT"/>


##<font color=#59B09E>**3. De Challenges**
<font color=#CF62A4>Je kan nu kiezen, ga je voor de Haven compliance infrastructuur challenge [(4.1)](https://dev.azure.com/wigo4it/Cloud%20Foundation/_wiki/wikis/Cloud-Foundation.wiki/1756/AKS-Challenge?_a=edit&anchor=%3Cfont-color%3D%2359b09e%3E4.1-de-haven-compliancy-challenge) of voor het publiceren van een container-image uit je eigen private ACR (De Cats and Dogs Challenge [4.2)](https://dev.azure.com/wigo4it/Cloud%20Foundation/_wiki/wikis/Cloud-Foundation.wiki?wikiVersion=GBwikiMaster&pagePath=%2FAKS%20Challenge&pageId=1756&_a=edit&anchor=%3Cfont-color%3D%2359b09e%3E4.2-de-cats-and-dogs-challenge), of gewoon beide?





###<font color=#59B09E>3.1 De Haven Compliancy challenge

De Haven Compliancy challenge is gebaseerd op de Haven Compliancy Checker (HCC). Deze HCC is een binary die kan worden gedownload van de Common Ground site. Deze binary zal een paar checks uitvoeren op je zojuist uitgerolde AKS-cluster en het resultaat daarvan als volgt weergeven:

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
> 3. Nu kunnen we de Haven Compliancy Checker uitvoeren:
```
./haven-v8.0.0-linux-amd64 check
```
> Deze zal alles is goed gaan dezelfde uitkomst geven als hierboven.

<font color=#CF62A4>**Succes met deze challenge. Uiteraard zijn de oplossingen beschikbaar, maar voordat we die geven mogen jullie de komende 30 minuten eerst zelf aan de slag.**

>tip : je hoeft niks weg te gooien en waarschijnlijk iets nieuws moeten toevoegen aan de AKS-Cluster

<br>

###<font color=#59B09E>3.2 De Cats and Dogs Challenge
Deze challenge gaat over het creëren van een mini voting webapp met een _fronted_ (website) en _backend_ (database) inclusief externe load balancer (ELB) om deze omgeving vanaf internet te kunnen benaderen. Deze omgeving ga je creëren op basis van publieke container images die je eerst "privé" gaat maken door deze toe te voegen aan je eigen ACR. Op basis van deze ACR images ga je deze mini voting webapp hosten op je eigen AKS-cluster.

Om je een beetje op weg te helpen kan je met de onderstaande stappen je ACR vullen met twee publiek beschikbare images:

>Importeer de publieke frontend image naar je eigen ACR:
```
az acr import -n acr$USERNAME --source mcr.microsoft.com/azuredocs/azure-vote-front:v1 --image failfastfeast/vote-frontend:v1
```

>Importeer de publieke backend image naar je eigen ACR:
```
az acr import -n acr$USERNAME --source mcr.microsoft.com/oss/bitnami/redis:6.0.8 --image failfastfeast/vote-backend:v1
```

Als alles goed is gegaan heb je nu twee repositories in je eigen ACR:<br>
![image.png](/.attachments/image-8e6fd8bc-6937-4a8a-8d18-591a9ab98416.png)

Of gebruik de az cli als een echte pro: ```az acr repository list -n acr$USERNAME```

De orkestratie van een multi _deployment_ van meerdere images (frontend en backend inclusief een ELB) op een Kubernetes omgeving gaat op basis van een YAML file. Een voorbeeld hiervan kan je m.b.v. git downloaden.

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
<font color=#CF62A4>**Vanaf hier begint de echte challenge. Het is nu aan jou om op basis van beide images (frontend / backend) een werkende webapplicatie te maken die bereikbaar is via internet (ELB) en draait op je eigen AKS-Cluster. Als dit gelukt is, kan je de frontend hoog beschikbaar maken door er minimaal 2 replicas (pods) voor in te zetten.**

![image.png](/.attachments/image-9cb13b5e-7721-4342-b20b-3e392e07e46f.png)



<!-
#<font color=#CF62A4>4. De oplossingen

##<font color=#CF62A4>4.1 Haven Compliancy Challenge

>###<font color=#CF62A4>4.1.1 AKS Nodes en Availability Zones
Controleer hoeveel nodes je hebt en in welke Availability Zones deze draaien:
```
kubectl get nodes -o custom-columns=NAME:'{.metadata.name}',REGION:'{.metadata.labels.topology\.kubernetes\.io/region}',ZONE:'{metadata.labels.topology\.kubernetes\.io/zone}'
```
Omdat je de bestaande nodepool1 niet meer kan uitbreiden over meerdere Availability Zones (dit moet je opgeven bij creatie) moet je een nieuwe node pool aanmaken (nodepool2):
```
az aks nodepool add -g rg-aks-$USERNAME -n nodepool2 --cluster-name aks$USERNAME --node-count 3 --zones 1 2 3
```
>###<font color=#CF62A4>4.1.2 AKS versie upgrade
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



##<font color=#CF62A4>4.2 Cats and Dogs Challenge

>###<font color=#CF62A4>4.2.1 AKS YAML Deployment

Hier onder een voorbeel van een YAML file die werkt (gebaseerd op de username hamj):
> tip: zie image sectie van de YAML
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vote-backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vote-backend
  template:
    metadata:
      labels:
        app: vote-backend
    spec:
      nodeSelector:
        "beta.kubernetes.io/os": linux
      containers:
      - name: azure-vote-back
        image: acrhamj.azurecr.io/failfastfeast/vote-backend:v1
        env:
        - name: ALLOW_EMPTY_PASSWORD
          value: "yes"
        ports:
        - containerPort: 6379
          name: redis
---
apiVersion: v1
kind: Service
metadata:
  name: vote-backend
spec:
  ports:
  - port: 6379
  selector:
    app: vote-backend
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vote-frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: vote-frontend
  strategy:
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  minReadySeconds: 5 
  template:
    metadata:
      labels:
        app: vote-frontend
    spec:
      nodeSelector:
        "beta.kubernetes.io/os": linux
      containers:
      - name: vote-frontend
        image: acrhamj.azurecr.io/failfastfeast/vote-frontend:v1
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 250m
          limits:
            cpu: 500m
        env:
        - name: REDIS
          value: "vote-backend"
---
apiVersion: v1
kind: Service
metadata:
  name: vote-frontend
spec:
  type: LoadBalancer
  ports:
  - port: 80
  selector:
    app: vote-frontend

```
Vertel AKS dat deze YAML file moet worden uitgevoerd:
```
kubectl apply -f cats-and-dogs.yaml
```
Omdat je in .kube/config file hebt staan waar het commando kubectl je AKS-Cluster kan vinden en hoe hij daarop moet inloggen hoef je dit niet op te geven.

>###<font color=#CF62A4>4.2.2 Get Public IP-Adress
Met het volgende commando vraag je het public IP op van de vote-frontend pod:

```
kubectl get service vote-frontend
```
Of kijk in de portal:

![image.png](/.attachments/image-689fc0c6-ea3d-455c-9e32-a8f78a2e1979.png)

>###<font color=#CF62A4>4.2.3 Voeg een extra frontend AKS pod toe
Om een extra frontend pod toe te voegen pas je de cats-and-dogs.YAML aan:
```
code cats-and-dogs.yaml
```
![image.png](/.attachments/image-52361be8-5cd7-4dc3-a1d0-b946205661ef.png)

En run kubectl apply opnieuw. AKS is gebaseerd op desired state en zal dan ook alleen de wijziging doorvoeren.

```
kubectl apply -f cats-and-dogs.yaml
```
Nu gaan we nog een stapje verder en gooien één van de twee frontend pods weg (welke mag je zelf kiezen).
```
kubectl get pod
```
![image.png](/.attachments/image-b6e561b9-65e5-47b6-8b91-6d6e3c59aee0.png)
```
kubectl delete pod vote-frontend-7696bb8f89-bbzn8
```
Uiteraad moet je hier je eigen pod opgeven.

Wat er nu gebeurd is een mooi voorbeeld hoe krachtig AKS (Kubernetes) is. Ondanks dat wij net een pod hebben verwijderd weet AKS dat er twee moeten zijn ([desired state](https://kubernetes.io/docs/concepts/overview/working-with-objects/kubernetes-objects/)). Hij maakt er daarom zelf gelijk weer één aan. In de de wandelgangen noemen wij dit ook wel: John Dieleman proof! Geloof je het niet, kijk zelf maar:
```
kubectl get pod
```

**Wij hopen dat er veel is fout gegaan, dat jullie lol hebben gehad en misschien zelfs wel wat geleerd. 
Het Cloud Engineering en Enablement team.**

<IMG  src="https://memegenerator.net/img/instances/85572533.jpg"/>
