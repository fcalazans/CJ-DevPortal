---
title: Implementation
deprecated: false
hidden: false
metadata:
  robots: index
---
<DynamicCodeBlock
  snippet={`<script type='text/javascript'>
(function(a,b,c,d){
a='https://www.mczbf.com/tags/{{tagId}}/tag.js';
b=document;c='script';d=b.createElement(c);d.src=a;
d.type='text/java'+c;d.async=true;
d.id='cjapitag';
a=b.getElementsByTagName(c)[0];a.parentNode.insertBefore(d,a)
})();
</script>`}
  params={[
    { key: "tagId", fallback: "tagId" }
  ]}
  />

<br />
