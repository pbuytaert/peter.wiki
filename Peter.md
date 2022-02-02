@base <https://digitalarchitect.be/peter> .
@prefix foaf: <http://xmlns.com/foaf/0.1/>.
@prefix xsd: <http://www.w3.org/2001/XMLSchema#>.
@prefix schema: <http://schema.org/>.

<https://digitalarchitect.be/#me> a foaf:Person, foaf:Agent ;
                                foaf:name "Peter Buytaert"^^xsd:string.
<https://data.knows.idlab.ugent.be/event/solid-linked-data-workshops-2022-01/#> a schema:event ;
        schema:name "Solid and Linked Data workshops";
        schema:contributor ( 
<https://pietercolpaert.be/#me>
<https://pieterheyvaert.com/#me> 
       );
       schema:attendee (
<https://digitalarchitect.be/#me>        
       ).
