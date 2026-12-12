SHELL := /bin/bash
COMMIT ?= $(shell git rev-parse HEAD)
ARGS = 

.PHONY: ansible-debian

# ARCH=$(shell uname -m)
# ifeq ($(ARCH), arm64) # reset for MacOS
# 	ARCH=aarch64
# endif
# ARGS+=--build-arg ARCH=$(ARCH)

PLATFORM=--platform=linux/arm64
#PLATFORM=--platform=linux/amd64
#PLATFORM=--platform=linux/amd64,linux/arm64

all: ansible-debian

out:
	-mkdir $@

ansible-debian: | out
	docker build \
	        $(ARGS) \
	        -f Dockerfile.debian $(PLATFORM) \
		--build-arg COMMIT=$(COMMIT) \
                --build-arg BUILD_DATE="$(shell date +%Y-%m-%d_%H.%M.%S)" \
	        --build-context db=../../../src/vault-db \
	        --build-context ingestion=../../../src/ingestion \
	        --build-context distribution=../../../src/distribution \
                --output type=local,dest=./out,platform-split=true,mode=delete \
        -t $@:$(COMMIT) .

clean:
	rm -rf ./out
	-docker rmi ansible-debian:$(COMMIT)

run:
	docker run -d --rm --name ansible-debian-testing \
	--entrypoint /bin/sleep ansible-debian:$(COMMIT) 365d

exec:
	docker exec -it ansible-debian-testing bash
down:
	-docker stop ansible-debian-testing
	docker rm ansible-debian-testing

