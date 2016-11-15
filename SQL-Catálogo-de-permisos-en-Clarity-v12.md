```bash
with x as (SELECT C.ID`
 `, C.CODE`
 `, C.RIGHT_CODE`
 `, NLS.NAME`
 `, NLS.DESCRIPTION`
 `, NLS.LANGUAGE_CODE`
 `FROM ODF_OBJECTS C, CMN_CAPTIONS_NLS NLS`
 `WHERE NLS.TABLE_NAME ='ODF_OBJECTS'`
 `AND NLS.PK_ID = C.ID)`
`SELECT`
 `sg.id,`
 `sg.RIGHT_TYPE,`
 `NVL(x.name,DECODE(sg.RIGHT_TYPE,'SYSTEM',x.name,sg.RIGHT_TYPE)) as NAME,`
 `x.description,`
 `sg.GROUP_NAME,`
 `sg.DESCRIPTION as group_desc_en,`
 `sg2.DESCRIPTION as group_desc_es,`
 `sg.GROUP_CODE,`
 `sg.GLOBAL_RIGHT_TYPE,`
 `sg.is_active`
`FROM CMN_SEC_GROUPS_V sg`
`LEFT OUTER JOIN x ON sg.RIGHT_TYPE = x.right_code AND x.language_code = 'en'`
`INNER JOIN CMN_SEC_GROUPS_V SG2 ON sg.id = sg2.id AND sg2.language_code = 'es'`
`WHERE sg.language_code ='en'`
`AND SG.RIGHT_TYPE IS NOT NULL`
`order by x.NAME, SG.GROUP_NAME
```