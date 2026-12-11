### Steps to run the kubernetes declarative

1. create development.yaml file and then execute below code to access app in 8080 port of localhost browser

    <code>
    
        kubectl apply -f deployment.yaml

        kubectl apply -f service.yaml

        cd .\cloud-provider-kind\

        -- update the $NET_MODE-host with kind in docker-compose file of cloud-provider-kind

        docker compose up -d
   
    </code>

