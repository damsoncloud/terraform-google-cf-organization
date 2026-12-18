# Damson Cloud GCP Cloud Foundations: organisation

Terraform module of the Damson Cloud GCP Cloud Foundations configuring a Google Cloud organisation:

* the Observability and API Management Hub projects, the billing notification channel and the budgets of the foundations' projects,
* the billing disabler service account,
* authoritative organisation and folder IAM, including the organisation's Data Access audit log configuration,
* the organisation-level Model Armour floor setting,
* the Apps Script project, the Standard Cloud Project of every Apps Script ([`modules/apps-script`](modules/apps-script)), created by default,
* optionally, the Shared VPC host projects in the common environment's folder, one inside and one outside the VPC Service Controls perimeter by default, configured by
  [cf-shared-vpc](https://github.com/damsoncloud/terraform-google-cf-shared-vpc),
* optionally, one Firebase project per environment folder ([`modules/firebase`](modules/firebase)), to which Firebase is added in the Firebase console,
* optionally, the organisation-level part of the Microsoft Defender for Cloud integration ([`modules/defender-for-cloud`](modules/defender-for-cloud)).

Submodules, applied in the same Terraform state:

* `modules/org-policies` - organisation policies, with dry-run and enforced modes,
* `modules/vpc-service-controls` - the access policy and the VPC Service Controls perimeter, with dry-run and enforced modes.

> [!WARNING]
> The organisation and folder IAM policies are authoritative: every binding not declared through the inputs is removed, including the existing ones and those of Google-managed
> service agents granted at the organisation level. Add the bindings to keep to `additional_organization_bindings` and `additional_folder_bindings`.
>
> The plan shows the members of every binding, so that the bindings it removes can be reviewed, except the service accounts which the same apply creates: they are known only then,
> and no existing binding can hold them.

## Usage

```hcl
module "organization" {
  source  = "damsoncloud/cf-organization/google"
  version = "X.Y.Z"

  organization_id = "123456789012"
  domain              = "example.com"
  environment_tag_key = module.hierarchy.environment_tag_key_namespaced_name
  folders             = module.hierarchy.folders
  billing_account     = "012345-6789AB-CDEF01"

  bootstrap_project_id            = module.bootstrap.project_id
  tf_bootstrap_email              = module.bootstrap.tf_bootstrap_email
  tf_bootstrap_organization_roles = module.bootstrap.tf_bootstrap_organization_roles
  tf_plan_email                   = module.bootstrap.tf_plan_email
  tf_plan_organization_roles      = module.bootstrap.tf_plan_organization_roles
  tf_environment_emails           = module.bootstrap.tf_environment_emails
}
```

Pin an exact version. New versions are published as immutable GitHub releases with `vX.Y.Z` tags, following [semantic versioning](https://semver.org/).

See [`examples/basic`](examples/basic) for the module applied with cf-hierarchy and cf-bootstrap, and [`examples/complete`](examples/complete) for the organisation policies,
the perimeter, Firebase and the Shared VPC host projects: the `prod` host project in the perimeter, Shared VPC hosts restricted to the common environment's folder, and the
network administrators group allowed into the perimeter.

### Several organisations

For a customer with several organisations sharing one bootstrap project (cf-bootstrap's `additional_organizations`), the module is applied once per organisation.
In the further organisations:

* `bootstrap_project_id` is null, as the bootstrap project is budgeted in its own organisation,
* `tf_environment_emails` are the organisation's deployers from cf-bootstrap's `additional_organizations` output,
* `tf-bootstrap`, `tf-plan` and the deployers belong to another organisation, so the org-policies submodule allows them through `additional_allowed_members`, and the
  vpc-service-controls submodule gets them as `deployers`.

<!-- BEGIN_TF_DOCS -->
<!-- markdownlint-capture -->
<!-- markdownlint-disable MD013 -->
## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| additional\_folder\_bindings | Further folder members by folder name and role. | `map(map(list(string)))` | `{}` | no |
| additional\_organization\_bindings | Further organisation members by role, e.g. `serviceAccount:` or `group:` members, and the Google-managed service agents granted at the organisation level, which the authoritative policy would remove otherwise. | `map(list(string))` | `{}` | no |
| api\_management\_project\_id | ID of the API Management Hub project. Generated as `<common short name>-api-management-hub-<suffix>`, e.g. `cmn-api-management-hub-<suffix>`, with the suffix of a generated Observability project ID, when null; set it to keep the ID of an existing project. | `string` | `null` | no |
| apps\_script | The Apps Script project in the common environment's folder, the Standard Cloud Project of every Apps Script; not created when null:   `project_id`, generated as `<common short name>-apps-script-<suffix>` when null;   `budget_amount`, in the billing account's currency;   `apis`, the APIs used by the Apps Scripts. | ```object({ project_id = optional(string) budget_amount = optional(number, 10) apis = optional(list(string), [ "admin.googleapis.com", "docs.googleapis.com", "drive.googleapis.com", "gmail.googleapis.com", "telemetry.googleapis.com", ]) })``` | `{}` | no |
| audit\_log\_types | Data Access audit log types enabled for all services in the organisation; none when empty. Admin Activity audit logs are always written. | `list(string)` | ```[ "ADMIN_READ", "DATA_READ", "DATA_WRITE" ]``` | no |
| billing\_account | ID of the billing account of the foundations' projects and their budgets, e.g. `012345-6789AB-CDEF01`. | `string` | n/a | yes |
| billing\_admins\_group\_name | Name of the group administering the billing account, without the domain, notified of the budgets' alerts. | `string` | `"gcp-billing-admins"` | no |
| bootstrap\_project\_id | ID of the bootstrap project, e.g. the `project_id` output of cf-bootstrap, which gets a budget. No budget is created when null, e.g. in the further organisations of cf-bootstrap's `additional_organizations`, whose bootstrap project is budgeted in its own organisation. | `string` | `null` | no |
| budget\_amounts | Budget amounts of the foundations' projects, in the billing account's currency, alerting at 50%, 70% and 100%. | ```object({ bootstrap = optional(number, 100) observability = optional(number, 100) api_management = optional(number, 100) })``` | `{}` | no |
| defender\_for\_cloud | Whether the organisation-level part of the Microsoft Defender for Cloud integration is created ([`modules/defender-for-cloud`](modules/defender-for-cloud)): its service accounts in the Observability project, its organisation custom roles and its organisation roles, including those of Microsoft's agentless scanning identities, which the org-policies submodule must allow (the `defender_for_cloud` output's `external_members`). cf-observability sets up the rest of the integration. | `bool` | `false` | no |
| domain | Domain of the organisation's groups, e.g. `example.com` for `gcp-organization-admins@example.com`. | `string` | n/a | yes |
| environment\_deployer\_roles | Roles of each environment deployer service account on its environment folder. | `list(string)` | ```[ "roles/resourcemanager.projectIamAdmin", "roles/writer" ]``` | no |
| environment\_group\_roles | Roles of each environment folder's groups by group name suffix; e.g. `sres` grants the roles to `gcp-dev-sres` on the `development` folder. | `map(list(string))` | ```{ "sres": [ "roles/iam.siteReliabilityEngineer" ], "viewers": [ "roles/reader" ] }``` | no |
| environment\_tag\_key | Namespaced name of the `environment` tag key (`<organization_id>/environment`), e.g. the `environment_tag_key_namespaced_name` output of cf-hierarchy. The groups granted roles on a folder see it through the Folder Viewer role on the organisation, limited to the folder's tag value. | `string` | n/a | yes |
| firebase | The Firebase projects, one per environment folder, to which Firebase is added in the Firebase console; not created when null:   `environments`, the environment folders with a Firebase project, all but the common one when null;   `project_ids`, by environment folder name, generated as `<short name>-firebase-<suffix>` for the others;   `budget_amount`, of each project, in the billing account's currency;   `apis`, the Firebase APIs enabled in the projects, and allowed there by the org-policies submodule;   `developers`, the group, by environment folder name, granted the Firebase Develop, Grow and Quality Admin roles on the folder. | ```object({ environments = optional(list(string)) project_ids = optional(map(string), {}) budget_amount = optional(number, 100) apis = optional(list(string), [ "firebaseappcheck.googleapis.com", "firebaseapphosting.googleapis.com", "firebasedataconnect.googleapis.com", "firebaserules.googleapis.com", "firebasestorage.googleapis.com", "firebasevertexai.googleapis.com", "firestore.googleapis.com", "firestorekeyvisualizer.googleapis.com", ]) developers = optional(map(string), { development = "gcp-dev-developers" }) })``` | `null` | no |
| folder\_group\_roles | Further roles of groups on folders, by folder name and group name without the domain. | `map(map(list(string)))` | ```{ "development": { "gcp-dev-developers": [ "roles/iam.databasesAdmin", "roles/iam.devOps", "roles/iam.infrastructureAdmin" ] } }``` | no |
| folders | The folders by folder name, e.g. the `folders` output of cf-hierarchy, each tagged with its name as the `environment` tag value:   `id`, the resource name (`folders/<id>`);   `short_name`, the environment's short name, null for folders other than environments;   `common`, whether it is the common environment. Each folder's IAM policy is set authoritatively, and each environment folder gets the `gcp-<short name>-<suffix>` groups of `environment_group_roles`. The foundations' projects are created in the common environment's folder and their generated IDs start with its short name. | ```map(object({ id = string short_name = optional(string) common = optional(bool, false) }))``` | n/a | yes |
| legacy\_admins\_group\_name | Name of the group administering the `legacy` folder, without the domain. | `string` | `"gcp-legacy-admins"` | no |
| legacy\_admins\_roles | Roles of the legacy administrators group on the `legacy` folder, if it is one of the folders. | `list(string)` | ```[ "roles/admin" ]``` | no |
| model\_armor | Organisation-level Model Armour floor setting, the minimum filters of every Model Armour template in the organisation:   `enforcement`, whether templates weaker than the floor setting are rejected;   `confidence_level`, the confidence level of the Responsible AI and the prompt injection and jailbreak filters: `LOW_AND_ABOVE`, `MEDIUM_AND_ABOVE` or `HIGH`;   `responsible_ai_filters`, the Responsible AI filters: `SEXUALLY_EXPLICIT`, `HATE_SPEECH`, `HARASSMENT` or `DANGEROUS`;   `prompt_injection_and_jailbreak`, `malicious_uri` and `sensitive_data_protection` (basic configuration), whether these filters are enabled;   `multi_language_detection`, whether prompts and responses are screened in all supported languages. | ```object({ enforcement = optional(bool, true) confidence_level = optional(string, "MEDIUM_AND_ABOVE") responsible_ai_filters = optional(list(string), ["DANGEROUS", "HARASSMENT", "HATE_SPEECH", "SEXUALLY_EXPLICIT"]) prompt_injection_and_jailbreak = optional(bool, true) malicious_uri = optional(bool, true) sensitive_data_protection = optional(bool, true) multi_language_detection = optional(bool, true) })``` | `{}` | no |
| observability\_project\_id | ID of the Observability project. Generated as `<common short name>-observability-<suffix>`, e.g. `cmn-observability-<suffix>`, with a random 4 hexadecimal characters suffix, when null; set it to keep the ID of an existing project. | `string` | `null` | no |
| organization\_group\_roles | Organisation roles by group name, without the domain. | `map(list(string))` | ```{ "gcp-billing-admins": [ "roles/billing.admin", "roles/billing.creator" ], "gcp-organization-admins": [ "roles/billing.user", "roles/resourcemanager.organizationAdmin", "roles/resourcemanager.projectCreator" ] }``` | no |
| organization\_id | ID of the organisation, whose IAM policy is set authoritatively. | `string` | n/a | yes |
| perimeter\_groups | The groups whose members access the VPC Service Controls perimeter's projects from outside it, from any source, returned by the `perimeter_groups` output for the vpc-service-controls submodule's `groups` input:   `organization`, organisation groups by name, without the domain;   `environments`, the environment folders, besides the common environment's, whose groups are allowed;   `suffixes`, the suffixes of the allowed `gcp-<short name>-<suffix>` groups of the common environment and those environments. | ```object({ organization = optional(list(string), ["gcp-organization-admins"]) environments = optional(list(string), ["production"]) suffixes = optional(list(string), ["sres", "viewers"]) })``` | `{}` | no |
| shared\_vpc | The Shared VPC host projects in the common environment's folder, configured by cf-shared-vpc; not created when null:   `host_projects`, by name, one for the environments in the VPC Service Controls perimeter and one for the others by default,   as a host project and its service projects must be in the same perimeter:     `project_id`, generated as `<common short name>-shared-vpcs-<name>-<suffix>` when null;     `budget_amount`, in the billing account's currency. | ```object({ host_projects = optional(map(object({ project_id = optional(string) budget_amount = optional(number, 100) })), { prod = {}, nonprod = {} }) })``` | `null` | no |
| tf\_bootstrap\_email | Email of the `tf-bootstrap` service account, e.g. the `tf_bootstrap_email` output of cf-bootstrap. | `string` | n/a | yes |
| tf\_bootstrap\_organization\_roles | Organisation roles of `tf-bootstrap`, e.g. the `tf_bootstrap_organization_roles` output of cf-bootstrap. | `list(string)` | n/a | yes |
| tf\_environment\_emails | Emails of the environment deployer service accounts by environment folder name, e.g. the `tf_environment_emails` output of cf-bootstrap. Each gets `environment_deployer_roles` on its folder. | `map(string)` | n/a | yes |
| tf\_plan\_email | Email of the `tf-plan` service account, e.g. the `tf_plan_email` output of cf-bootstrap. | `string` | n/a | yes |
| tf\_plan\_organization\_roles | Organisation roles of `tf-plan`, e.g. the `tf_plan_organization_roles` output of cf-bootstrap. | `list(string)` | n/a | yes |

## Outputs

| Name | Description |
| ---- | ----------- |
| api\_management\_project\_id | ID of the API Management Hub project. |
| api\_management\_project\_number | Number of the API Management Hub project, e.g. for the membership of the vpc-service-controls submodule's perimeter. |
| apps\_script\_project | ID and number of the Apps Script project, the Standard Cloud Project of every Apps Script; null when not created. |
| billing\_disabler\_email | Email of the billing disabler service account, running the billing disabler deployed by cf-observability. |
| billing\_disabler\_project\_roles | Roles of the billing disabler service account on each project with the billing disabler enabled, granted by cf-gcp-project. |
| billing\_notification\_channel | ID of the notification channel of the billing administrators group (`projects/<project>/notificationChannels/<id>`). |
| defender\_for\_cloud | The Microsoft Defender for Cloud integration's organisation-level part, for the `azure_integration` input of cf-observability; null when not created:   `service_accounts`, their emails by name;   `log_collection_role`, the custom role consuming the audit log subscription;   `external_members`, Microsoft's identities granted organisation roles, for the org-policies submodule's `additional_allowed_members`. |
| firebase\_apis | Firebase APIs enabled in the Firebase projects, for the org-policies submodule's `firebase` input; empty when Firebase is not set up. |
| firebase\_projects | IDs and numbers of the Firebase projects, by environment folder name, e.g. for the org-policies submodule's `firebase` input and the perimeter's membership of the production one. |
| model\_armor | Filters of the organisation's Model Armour floor setting, the `model_armor` input with its defaults except `enforcement`, for the project-level Agent Platform and Google MCP server floor settings of cf-gcp-project, which replace the organisation's filters and screen only with their own enforcement enabled. |
| observability\_project\_id | ID of the Observability project. |
| observability\_project\_number | Number of the Observability project, e.g. for the membership of the vpc-service-controls submodule's perimeter. |
| perimeter\_groups | Emails of the groups whose members access the VPC Service Controls perimeter's projects from outside it, for the vpc-service-controls submodule's `groups` input. |
| shared\_vpc\_projects | IDs and numbers of the Shared VPC host projects, by name, for cf-shared-vpc and the perimeter's membership of the host project of its environments; empty when not created. |
<!-- markdownlint-restore -->
<!-- END_TF_DOCS -->

## Releases

Releases are dispatched manually on `main` with the [`release.yaml`](.github/workflows/release.yaml) workflow, choosing the part of the version to increase. It calls the
[`github-release.yaml`](https://github.com/damsoncloud/dcp.sdlc#reusable-workflows) reusable workflow, which creates the GitHub release and its tag. The Terraform Registry
publishes the new version from the tag.

## Security

See [SECURITY.md](SECURITY.md) for how to report vulnerabilities.

## Development

The repository uses [devenv](https://devenv.sh) with the shared [devenvbase](https://github.com/damsoncloud/dcp.sdlc/blob/main/devenvbase/README.md), pinned to a
[dcp.sdlc](https://github.com/damsoncloud/dcp.sdlc) release in `devenv.yaml`.

* `devenv shell` starts the shell.
* `devenv test` runs the git hooks and tests.
* `terraform_docs` regenerates the inputs and outputs above, which the `terraform-docs` git hook also does on commit.

An upgrade pull request is opened automatically when a newer dcp.sdlc release is available. To upgrade sooner, run `devenv shell -- dcp_sdlc_upgrade_pr`, which also updates the
devenv inputs, runs the tests and opens a pull request.

## Licence

[Apache License 2.0](LICENSE)
