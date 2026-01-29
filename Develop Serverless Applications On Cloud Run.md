# DEVELOP SERVERLESS APPLICATIONS ON CLOUD RUN  
  
## TASK 1. ENABLE A PUBLIC SERVICE  
  
\#Set the Environment Variables in CloudShell  
export PUBLIC_BILLING_SERVICE=public-billing-service-835  
export FRONTEND_STAGING_SERVICE=frontend-staging-service-686  
export PRIVATE_BILLING_SERVICE=private-billing-service-137  
export BILLING_SERVICE_ACCOUNT=billing-service-sa-452  
export BILLING_PROD_SERVICE=billing-prod-service-693  
export FRONTEND_SERVICE_ACCOUNT=frontend-service-sa-947  
export FRONTEND_PRODUCTION_SERVICE=frontend-prod-service-275  
export PROJECT_ID=qwiklabs-gcp-00-812e9a0b9b06  
  
cd ~/pet-theory/lab07/unit-api-billing  
gcloud builds submit --tag gcr.io/$PROJECT_ID/billing-staging-api:0.1  
  
gcloud run deploy $PUBLIC_BILLING_SERVICE \\  
--image gcr.io/$PROJECT_ID/billing-staging-api:0.1 \\  
--quiet  
  
## TASK 2. DEPLOY A FRONTEND SERVICE  
  
cd ~/pet-theory/lab07/staging-frontend-billing  
gcloud builds submit \\  
--tag gcr.io/$PROJECT_ID/frontend-staging:0.1  
  
gcloud run deploy $FRONTEND_STAGING_SERVICE \\  
--image gcr.io/$PROJECT_ID/frontend-staging:0.1 --quiet  
  
## TASK 3. DEPLOY A PRIVATE SERVICE  
  
cd ~/pet-theory/lab07/staging-api-billing  
gcloud builds submit \\  
--tag gcr.io/$PROJECT_ID/billing-staging-api:0.2  
  
gcloud run deploy $PRIVATE_BILLING_SERVICE \\  
--image gcr.io/$PROJECT_ID/billing-staging-api:0.2 \\  
--quiet  
  
#TASK 4. CREATE A BILLING SERVICE ACCOUNT  
  
gcloud iam service-accounts create $BILLING_SERVICE_ACCOUNT \\  
--display-name "Billing Service Account Cloud Run"  
  
## TASK 5. DEPLOY THE BILLING SERVICE  
  
cd ~/pet-theory/lab07/prod-api-billing  
gcloud builds submit \\  
--tag gcr.io/$PROJECT_ID/billing-prod-api:0.1  
  
gcloud run deploy $BILLING_PROD_SERVICE \\  
--image gcr.io/$PROJECT_ID/billing-prod-api:0.1 \\  
--quiet  
  
## TASK 6. FRONTEND SERVICE ACCOUNT  
  
gcloud iam service-accounts create $FRONTEND_SERVICE_ACCOUNT \\  
--display-name "Billing Service Account Cloud Run Invoker"  
#TASK 7. REDEPLOY THE FRONTEND SERVICE  
  
cd ~/pet-theory/lab07/prod-frontend-billing  
gcloud builds submit \\  
--tag gcr.io/$PROJECT_ID/frontend-prod:0.1  
  
gcloud run deploy $FRONTEND_PRODUCTION_SERVICE \\  
--image gcr.io/$PROJECT_ID/frontend-prod:0.1 \\  
--quiet  