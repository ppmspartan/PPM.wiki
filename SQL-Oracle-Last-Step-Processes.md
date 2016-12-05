```
-- Procesos asociados a proyectos con su ultimo paso.
with procesos as (
select
inv.id inv_id, rp.id rp_id, max(rs.start_date) fecha
  from clarity_user.bpm_def_processes                  dp,
       clarity_user.cmn_captions_nls                   cdp,
       clarity_user.bpm_def_process_versions           dpv,
       clarity_user.bpm_run_processes                  rp,
       clarity_user.bpm_run_steps                      rs
       ,clarity_user.cmn_captions_nls                  crs
       ,clarity_user.bpm_run_objects                   ro
       ,clarity_user.inv_investments                   inv
 where dp.id = cdp.pk_id
   and cdp.language_code = 'es' and cdp.table_name = 'BPM_DEF_PROCESSES'
   and dp.id = dpv.process_id
   and dpv.id = rp.process_version_id
   and rp.id = rs.process_instance_id
   and rs.step_id = crs.pk_id
   and crs.language_code = 'es' and crs.table_name = 'BPM_DEF_STEPS'
   and rp.id = ro.pk_id
   and ro.table_name = 'BPM_RUN_PROCESSES'
   and ro.object_type_code = 'project'
   and ro.object_id = inv.id
   and inv.odf_object_code = 'project'
group by inv.id, rp.id
)
select
inv.id as invid, inv.odf_object_code as object_code,
cdp.name as proceso, crs.name as last_step
,l.name,
rp.status_code process_status, 
rs.start_date as step_start, rs.end_date as step_end
  from clarity_user.bpm_def_processes                  dp,
       clarity_user.cmn_captions_nls                   cdp,
       clarity_user.bpm_def_process_versions           dpv,
       clarity_user.bpm_run_processes                  rp,
       clarity_user.bpm_run_steps                      rs
       ,clarity_user.cmn_captions_nls                  crs
       ,clarity_user.bpm_run_objects                   ro
       ,clarity_user.inv_investments                   inv
       , clarity_user.Odf_Ca_Project                   odfp
       ,procesos                                       p
       ,(select lookup_code, name from clarity_user.cmn_lookups_v where language_code = 'es' and lookup_type = 'MAP_BUNPASO') l
 where dp.id = cdp.pk_id
   and cdp.language_code = 'es' and cdp.table_name = 'BPM_DEF_PROCESSES'
   and dp.id = dpv.process_id
   and dpv.id = rp.process_version_id
   and rp.id = rs.process_instance_id
   and rs.step_id = crs.pk_id
   and crs.language_code = 'es' and crs.table_name = 'BPM_DEF_STEPS'
   and rp.id = ro.pk_id
   and ro.table_name = 'BPM_RUN_PROCESSES'
   and ro.object_type_code = 'project'
   and ro.object_id = inv.id
   and inv.id = p.inv_id
   and rp.id = p.rp_id
   and rs.start_date = p.fecha
   and odfp.id = inv.id
   and l.lookup_code = odfp.map_bunompaso
-- condiciones de filtro:
   and upper(crs.name) != upper(l.name)
   and inv.odf_object_code = 'project'
   and upper(cdp.name) like '%<any name>%'
```