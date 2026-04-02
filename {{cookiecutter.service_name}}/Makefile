.PHONY: create-use-case create-repository create-event build deploy

# =========================
# CREATE USE CASE
# =========================	
create-use-case:
	@echo "Creating use case: $(name)"
	mkdir -p src/application/$(name)
	touch src/application/$(name)/__init__.py
	touch src/application/$(name)/$(name).py
	touch src/application/$(name)/command.py
	touch src/application/$(name)/result.py
	touch src/application/$(name)/mapper.py

# =========================
# CREATE REPOSITORY
# =========================
create-repository:
	@echo "📦 Creating repository: $(name)"

	mkdir -p src/domain/repositories
	mkdir -p src/infra/repositories

	touch src/domain/repositories/$(name)_repository.py
	touch src/infra/repositories/$(name)_repository_impl.py

# =========================
# CREATE EVENT
# =========================
create-event:
	@echo "📡 Creating event: $(name)"

	mkdir -p src/domain/events

	touch src/domain/events/$(name)_event.py

# =========================
# AWS
# =========================
build:
	sam build

deploy:
	sam deploy