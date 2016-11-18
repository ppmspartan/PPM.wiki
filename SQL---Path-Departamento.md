

```select b.obs_PATH from prj_obs_associations dept,departments d,
(SELECT uni.id AS obs_id , SYS_CONNECT_BY_PATH(uni.name, '/') AS obs_PATH 
FROM prj_obs_units uni
WHERE uni.type_id = (select id from prj_obs_types where unique_name = 'map_ObsDept')
CONNECT BY PRIOR uni.ID = uni.PARENT_ID 
START WITH uni.id in (select id from prj_obs_units where depth = 1)
) b
where dept.unit_id=b.obs_id and dept.table_name='DPT_DEPARTMENT' and dept.record_id=d.id
and d.departcode="CODIGO DEPARTAMENTO"```