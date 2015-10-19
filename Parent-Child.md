Для того, чтобы создать связь родители-дети, необходимо сделать mapping перед тем как создавать индекс

`PUT /portal`
`{`
  `"mappings": {`
    `"crm_contacts": {},`
    `"crm_deals": {`
      `"_parent": {`
        `"type": "crm_contacts" `
      `}`
    `}`
  `}`
`}`