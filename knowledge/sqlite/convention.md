# SQLite conventions

- Follow existing table and column naming conventions. Prefer snake_case for new schemas and declare primary keys, foreign keys, `NOT NULL`, and `UNIQUE` according to data invariants.
- Keep migrations in version order. Preserve applied migrations and add new ones for changes. Test upgrades from the deployed schema with representative data.
