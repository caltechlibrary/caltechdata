
# Action Items

## Bugs

## Up next

- [ ] Need a cloud init YAML files for bringing up CaltechDATA on AWS as well as multipass VM
- [ ] Port the CaltechAUTHORS Multipass trusted-hosts fix into `cloud-init-multipass.yaml` (found 2026-11-20 on the CaltechTHESIS VM, which
      lacked it). `invenio.cfg` has `TRUSTED_HOSTS = ["data.caltech.edu"]`, so opening a Multipass VM by its IP gets 400 Bad Request, and
      Multipass changes the address at will. caltechauthors (`rsdoiel` branch, commit `6e58a4c`, local and unpushed) has
      `set_trusted_hosts.bash` and `rdm-trusted-hosts.service`: the script rewrites `INVENIO_TRUSTED_HOSTS` in the app's `.env` to localhost,
      127.0.0.1, 0.0.0.0, the production name, the VM's hostname and its current global addresses, and the service runs it at every boot
      before `rdm.service`, `rdm_rest.service` and `rdm_celery.service`; the setup script also runs it once after writing `.env`. Change the
      `.env` path and production name, and wait for the caltechauthors branch to settle before copying so the two stay identical. Related
      Multipass boot fixes in the same branch: `rdm-block-datacite.service` (`/etc/hosts` is rewritten at boot) and no listing of the `staff`
      and `www-data` groups. Also check this repo's `templates/` overrides for stale full-file copies of RDM templates (CaltechTHESIS's
      `records/detail.html` included a template v14 removed, so every record page returned 500).
- [x] (done 2026-11-09, live on `data.caltechlibrary.dev`; R8.7 certbot reissue still open) Mirror the 2026-11-05 CaltechAUTHORS changes here, on `rsdoiel`, and test them on `data.caltechlibrary.dev` so they are in place
      before the v14 migration: nginx files linked from the checkout (not copied), a check after every pull (`nginx-deploy.bash verify`,
      `.githooks/post-merge`, a `verify_rdm_boot.bash` check), and `admin/safe_to_reboot.bash` + `admin/caltechdata_down.bash` installed
      with RDM. Details, sources and test steps: `~/WorkLab/agents/projects/caltechdata/notes/mirror-caltechauthors-nginx-links-and-reboot-scripts.md`.

## GitHub

- [ ] issue #12 Fix resource type logos
- [ ] issue #23 Investigate why lastpass wants to autofill content in deposit form
- [ ] issue #27 Adding grant titles
- [ ] issue #30 Customize 404 page
- [ ] issue #31 Remove full record visibility from deposit form
- [ ] issue #32 Remove UI element for blocking record access
- [ ] issue #33 Test binder integration and make modification PR
      Check record 20169
- [ ] issue #34 Add Micropublication records to community
- [ ] issue #38 Micropublication record metadata changes
      Update related publication block to:

      The ubiquitylome of developing cortical neurons, microPublication Biology
      https://doi.org/10.17912/micropub.biology.000333 (with a working link, currently not clickable)

      Shalani Menon University of North Carolina at Chapel Hill
      Dennis Goldfarb University of North Carolina at Chapel Hill
      Emily M Cousins University of North Carolina at Chapel Hill
      M Ben Major University of North Carolina at Chapel Hill
      Stephanie Gupton University of North Carolina at Chapel Hill
      eng

      Ideally assign numbers to the affiliations and display something like:
      Shalani Menon 1 (superscript..)
      Dennis Goldfarb 1
      Emily M Cousins 1
      M Ben Major 1
      Stephanie Gupton 1
          1. University of North Carolina at Chapel Hill
- [ ] issue #39 Treatment of related publication field
      Should the related publication field be a custom field? Should it have a custom description type?
- [ ] issue #40 Add usage stats
      Transfer old stats from TIND. Determine if we use a description field or custom field. Transfer stats from matomo
- [ ] issue #41 Debug subjects search facets for communities
- [ ] issue #42 Add number of records to home page
- [ ] issue #48 Figure out how to restrict api endpoints to logged-in users
      Specifically grants
- [ ] issue #54 fix related publication
      Example https://data.caltech.edu/records/31xvj-ja180
- [ ] issue #55 Add updated data to DataCite serializer
      https://github.com/inveniosoftware/invenio-rdm-records/issues/1027, Needed for feeds harvesting
- [ ] issue #56 Reload resource types
      Figure out how to reload resource types so the Map item type mapping for DataCite makes more sense

      Then correct mapping in caltechdata_api
- [ ] issue #69 Update dates that archival content was added to CaltechDATA
      Dates that archival content were added to CaltechDATA was listed in the "Updated" date field in the old version of CaltechDATA. This didn't really make sense, and didn't get transferred to the new version of CaltechDATA. Figure out what date type makes sense, transfer from backup, and update https://github.com/caltechlibrary/caltechdata_usage
- [ ] issue #70 Add terms for maintainer and provider in controlled vocabulary for roles
      In the controlled vocabulary for roles at <https://github.com/caltechlibrary/caltechdata_api/blob/main/caltechdata_api/vocabularies/roles.yaml>, there currently are no roles matching the CodeMeta fields `maintainer` and `provider`. A bunch of Codemeta fields like contact do have suitable role terms, but not those two. To improve the mapping from CodeMeta to data.caltech.edu's InvenioRDM records, it would be useful to add `maintainer` and `provider` to the "roles" CV.
- [ ] issue #73 Add example startup scripts
      Our production instance does not bring up RDM automatically on reboot. It would be highly desirable to have example systemd style start up instructions documented.

          1. Document how to configure RDM to auto start on reboot
          2. Include example systemd scripts for bringing everything up appropriately under the right user account
- [ ] issue #80 Add dropdown for name search
      When the name search is not found, is should list Add... like the subjects field
- [ ] issue #81 Add caltechperson identifier
      So we can use the same name vocabulary for both authors and data
- [ ] issue #86 Reload bounding boxes for geology theses
      For all records in https://data.caltech.edu/communities/gps-theses/records?q=&l=list&p=1&s=10&sort=newest pull the metadata from DataCite e.g. https://api.datacite.org/dois/10.22002/d1.350 and see if they have

      ```
      geoLocations: [
      {
      geoLocationBox: {
      eastBoundLongitude: "-118.3",
      northBoundLatitude: "34.5",
      southBoundLatitude: "34.467",
      westBoundLongitude: "-118.4"
      }
      }
      ],
      ```

      If the DataCite approach doesn't work, it's also in a google sheet https://docs.google.com/spreadsheets/d/1Wf4npmEWucCPJ-Ly1Vr6fzZvo1Y_kz7iTahmV9UmVHE/edit?gid=0#gid=0

      If so send it to RDM in the format

      ```
      "geometry": {
                      "coordinates": [
                          [
                              [-105.92, 33.17],
                              [-106.0, 33.17],
                              [-106.0, 33.0],
                              [-105.92, 33.0],
                              [-105.92, 33.17],
                          ]
                      ],
                      "type": "Polygon",
      ```

      Check that this is serialized correctly to DataCite metadata by RDM. 

      Make a PR to the InvenioRDM documentation that indicates that Polygon is supported
- [ ] issue #89 Add checksum support to linked files
