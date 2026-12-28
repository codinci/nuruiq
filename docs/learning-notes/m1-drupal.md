# M1: Drupal

Read this beside the code in `data-intelligence-cms/web/modules/custom/nuruiq_core`.

## Drupal internals used here

**Configuration and content are different things.** Content types, fields, roles and workflows are configuration: exported to YAML, reviewed in Git, imported on deployment. Documents, users *and taxonomy terms* are content: they live only in the database. That is why the vocabularies are in `config/sync`, while the terms come from `ReferenceDataSeeder`.

**Entities, bundles, fields.** `node` is an entity type and `dataset` a bundle. A field has one *storage* (type, cardinality, shared by all bundles) and one *instance* per bundle (label, required, settings). In the database each configurable field is a table for current values, `node__field_x`, and one for all revisions, `node_revision__field_x`. Loading a node with 20 fields reads many tables, which is why Drupal relies on its entity cache.

**Content moderation.** A node can have a *default* revision, which visitors see, and a newer *pending* one. `Published` creates a default revision; `Draft` does not. So a second edition can be prepared while the first stays online. `testDraftDoesNotReplacePublishedRevision` shows it.

**Hooks and services.** Hooks are methods with a `#[Hook]` attribute on ordinary classes, registered as services, with dependencies injected through the constructor. Node's grant storage depends on the class that implements `hook_node_grants`. Injecting a service that needs that storage into the same class made a circular reference, hence the separate `NuruiqCoreInstallHooks`.

**Cache tags.** A rendered page carries tags such as `node:5`. Saving node 5 clears everything tagged with it. `ProcessingStatusRepository` bypasses the save, so it must invalidate the tag itself; otherwise readers would see an old status.

## Access as a data structure

`node_access` is an access control list held in a table: *(nid, realm, gid, view, update, delete)*. A user holds a set of *(realm, gid)* pairs. A listing becomes, in effect:

```sql
SELECT n.nid FROM node_field_data n
WHERE EXISTS (
  SELECT 1 FROM node_access na
  WHERE na.nid = n.nid AND na.grant_view = 1
    AND ((na.realm = 'nuruiq_public' AND na.gid = 1) OR ...)
);
```

The database does the filtering, so counts and pages are right. The price is paid on write, and all rows must be recalculated when the rules change.

**The bug worth remembering.** Grants only ever *add* access: one matching row is enough. Drupal's installer adds `nid 0, realm all, grant_view 1`, meaning "everybody, every node", for sites without an access module. Our correct, restrictive rows had no effect beside it. The kernel tests created the tables without that row and passed. The lesson: a test environment that differs from production in one row can hide the one defect that matters.

## Database and concurrency

- `READ COMMITTED` instead of MariaDB's default `REPEATABLE READ`. The default takes gap locks, which cause deadlocks when requests write to neighbouring cache rows.
- The status table is written with a merge ("insert, or update if present"). Two writers can still race, and the last one wins. The [outbox](m2-ingestion.md#two-processes-one-row) prevents that for the pipeline.
- The index on `(status, changed)` serves "failed, newest first": equality column first, then the sort column. Reversed, it could not serve that query.

## Performance trade-offs

- Status in its own table costs one query per document that shows it. A list of 50 documents makes 50 queries. That is acceptable now; the dashboard should read the table directly.
- Grants make reading listings cheap and changing the rules expensive.
- The tests build their site once per class (`#[ShareEnvironment]`) and take under two minutes. Built once per test, the same suite had not finished after eight minutes.

## Interview questions

1. Where would you store a value that a background process updates every few seconds for a published node, and why not in a field?
2. How do `hook_node_access()` and node grants differ? Which one makes a pager correct?
3. Explain a pending revision. What do visitors see?
4. Two developers change the same content type. How does the change reach production, and what can go wrong?
5. What is a gap lock?
6. Why should an access check fail closed? Find the place here where it does.

## Exercises

1. **See the bug.** Comment out the body of `modulesInstalled()`, run `docker compose down --volumes` and `up -d --build` (this deletes your local content), then the smoke test. Which checks fail, and why do the ones for unpublished documents still pass?
2. **Add an access level** `embargoed`: restricted until a date, public after it. Grants are stored rows, so what makes them change when the date passes? Write the test first.
3. **Compare what a form changes.** `ReviewedContentConstraintValidator` compares normalised values. Replace that with `hasAffectingChanges()`, rebuild, and run the kernel tests and the smoke test. What fails, and where? Find out what a browser changes in a form nobody touched.
4. **Trace a request.** Follow `GET /jsonapi/node/dataset` until the grants are added to the SQL. Name the alter hook.
5. **Change a permission.** Give reviewers `edit any dataset content` in the UI, export, and read the diff. Which tests fail? If none, which test is missing?
