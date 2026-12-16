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

all: export

out/debian out/rockylinux:
	-mkdir -p $@

build-debian: debian-build
export-debian: debian

build-rockylinux: rockylinux-build
export-rockylinux: rockylinux

debian: OUTPUT=--output type=local,dest=./out/debian,platform-split=true,mode=delete
debian-build debian: DOCKERFILE=Dockerfile.debian

rockylinux: OUTPUT=--output type=local,dest=./out/rockylinux,platform-split=true,mode=delete
rockylinux-build rockylinux: DOCKERFILE=Dockerfile.rockylinux

debian rockylinux: TARGET=
debian-build rockylinux-build: OUTPUT=
debian-build rockylinux-build: TARGET=--target build

debian-build debian: | out/debian
rockylinux-build rockylinux: | out/rockylinux

debian-build debian rockylinux-build rockylinux:
	docker build \
	        $(ARGS) \
	        -f $(DOCKERFILE) \
		--build-arg COMMIT=$(COMMIT) \
                --build-arg BUILD_DATE="$(shell date +%Y-%m-%d_%H.%M.%S)" \
	        --build-context db=../../../src/vault-db \
	        --build-context ingestion=../../../src/ingestion \
	        --build-context distribution=../../../src/distribution \
	        $(PLATFORM) \
		$(TARGET) \
		$(OUTPUT) \
        -t ansible:$@ .

clean:
	rm -rf ./out
	-docker rmi ansible:debian ansible:debian-build
	-docker rmi ansible:rockylinux ansible:rockylinux-build

run-%:
	docker run -d --rm --name test-$* ansible:$*

exec-%:
	docker exec -it test-$* bash
down-%:
	-docker stop test-$*
	docker rm test-$*

run: run-$(FLAVOR)-build
exec: exec-$(FLAVOR)-build
down: down-$(FLAVOR)-build

build: rockylinux-build debian-build
export: export-rockylinux export-debian

show:
	@tree -L 5 out
