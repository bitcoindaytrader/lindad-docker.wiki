Please run these commands exactly!

yum -y update ;  yum -y install git docker-compose

git clone https://github.com/bitcoindaytrader/lindad-docker.git

mkdir -p /crypto/linda

cd lindad-docker/

cp Linda.conf.example /crypto/linda/Linda.conf

vi docker-compose.yml

vi /crypto/linda/Linda.conf

docker-compose up -d ; docker-compose exec daemon bash

Lindad -conf=/home/linda/.linda/Linda.conf masternode genkey

Lindad -conf=/home/linda/.linda/Linda.conf getaccountaddress mn01
(send exactly 30000000 to this address)

exit

# copy the genkey address into the masternodekey

vi /crypto/linda/Linda.conf

docker-compose down && docker-compose up -d

Lindad -conf=/home/linda/.linda/Linda.conf masternode outputs

(wait for the tx in maybe 10 minutes)