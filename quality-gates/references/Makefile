# Single entry point for every task. Humans, agents and CI all run these
# targets, so they can't drift apart. The language tool (go, mix, cargo, npm,
# uv) does the real work; this file only gives every repo the same names.
#
# Portable make only: this must run with GNU make and with the base make on
# OpenBSD and FreeBSD. No ifeq/ifdef, $(shell), $(wildcard), % rules or
# define. Anything that needs logic goes into a POSIX sh script under scripts/
# and is called from a target.

.POSIX:

# Edit these: one shell command line each. Until edited they fail on purpose,
# so an unedited template never looks green locally or in CI.
BUILD = echo "EDIT Makefile: set BUILD" >&2 && exit 1
TEST  = echo "EDIT Makefile: set TEST" >&2 && exit 1
LINT  = echo "EDIT Makefile: set LINT" >&2 && exit 1
AUDIT = echo "EDIT Makefile: set AUDIT" >&2 && exit 1
BENCH = echo "no benchmarks in this project" >&2 && exit 1
CLEAN = rm -f sbom.cdx.json
SBOM  = syft dir:. -o cyclonedx-json=sbom.cdx.json

# help comes first, so a bare `make` lists the targets instead of building.
help:
	@echo "targets:"
	@echo "  build   compile / bundle"
	@echo "  test    run the test suite"
	@echo "  lint    static checks and formatting"
	@echo "  audit   dependency + code vulnerability scan"
	@echo "  bench   benchmarks, compared against docs/bench/"
	@echo "  sbom    write a CycloneDX SBOM to sbom.cdx.json (needs syft)"
	@echo "  check   test + lint + audit, what every change must pass"
	@echo "  clean   remove generated files"

build:
	$(BUILD)

test:
	$(TEST)

lint:
	$(LINT)

audit:
	$(AUDIT)

bench:
	$(BENCH)

sbom:
	$(SBOM)

check: test lint audit

clean:
	$(CLEAN)

.PHONY: help build test lint audit bench sbom check clean
