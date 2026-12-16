SHELL := /bin/bash
COMMIT ?= $(shell git rev-parse HEAD)
ARGS = 

.PHONY: ansible-debian

# ARCH=$(shell uname -m)
# ifeq ($(ARCH), arm64) # reset for MacOS
# 	ARCH=aarch64
# endif
# ARGS+=--build-arg ARCH=$(ARCH)

PLATFORM=
# PLATFORM=--platform=linux/arm64
# PLATFORM=--platform=linux/amd64
# PLATFORM=--platform=linux/amd64,linux/arm64

TARGET=
OUTPUT=--output type=local,dest=./out,platform-split=true,mode=delete

all: export

out:
	-mkdir $@

build: ansible-debian-build
export: ansible-debian

ansible-debian-build: OUTPUT=
ansible-debian-build: TARGET=--target build
ansible-debian-build ansible-debian: | out
	docker build \
	        $(ARGS) \
	        -f Dockerfile.debian \
		--build-arg COMMIT=$(COMMIT) \
                --build-arg BUILD_DATE="$(shell date +%Y-%m-%d_%H.%M.%S)" \
	        --build-context db=../../../src/vault-db \
	        --build-context ingestion=../../../src/ingestion \
	        --build-context distribution=../../../src/distribution \
	        $(PLATFORM) \
		$(TARGET) \
		$(OUTPUT) \
        -t ansible-debian:$(COMMIT) .

clean:
	rm -rf ./out
	-docker rmi ansible-debian:$(COMMIT)

run:
	docker run -d --rm --name ansible-debian-testing ansible-debian:$(COMMIT)

exec:
	docker exec -it ansible-debian-testing bash
down:
	-docker stop ansible-debian-testing
	docker rm ansible-debian-testing

