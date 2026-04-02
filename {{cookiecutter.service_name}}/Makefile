.PHONY: create-use-case create-repository create-event build deploy

create-use-case:
	@echo "Creating use case: $(name)"
	mkdir -p src/application/$(name)
	touch src/application/$(name)/__init__.py
	touch src/application/$(name)/$(name).py
	touch src/application/$(name)/command.py
	touch src/application/$(name)/result.py
	touch src/application/$(name)/mapper.py

create-repository:
	@echo "Creating repository: $(name)"
	touch src/domain/repositories/$(name)_repository.py
	touch src/infra/repositories/$(name)_repository_impl.py

create-event:
	@echo "Creating event: $(name)"
	touch src/domain/events/$(name)_event.py

build:
	sam build

deploy:
	sam deploy
