Welcome to the proof_of_work wiki!

Proof of work
Sample Database with tables.
Private service providers Table structure
 
Licensing Company Table structures
 

PSP category Table structure
 
PSP Type Table Structure
 
PSP Owner Table Structure
 
District Tables structure
 
County Table structures
 
Sub county Table Structure
 
Parish Table Structure
 




Supervisor Table Structure.
 

Sample Query to Pick all details of all registered private service providers in Uganda
 
SELECT (‘ psp_type, psp_id, psp_name, phws, regnno, long_name, category, district_name, owner_name, owner.phone1 as owner_phone1, owner.phone2 as owner_phone2, supervisor.phone1 as sup_phone, supvsr_lname, supvsr_fname, village, psp_address1, psp_address2, trained_before, functional, reporting_dhis, county_name, subcounty_name, parish_name ’ )
FROM psp join (“licensingco”, “psp.fk_licenseCo_id = licensingco.licenseCo_id”),
	    join(“psp_category”, “psp.fk_category_id = psp_category.category_id”),
	    join(“psp_type”, “psp.fk_psp_type_id = psp_type.psp_type_id”),
	   join(“parish”, “psp.fk_parish_id = parish.parish_id”, “left”),
	   join("subcounty", "psp.fk_subcounty_id = subcounty.subcounty_id", "left"),
	   join("county", "psp.fk_county_id = county.county_id", "left"),
	  join("district", "psp.fk_district_id = district.district_id"),
	 join("owner", "psp.fk_owner_id = owner.owner_id", "left"),
	join("supervisor", "psp.fk_supervisor_id = supervisor.supervisor_id", "left"),
	join("(SELECT COUNT(phw_id) `phws`, `fk_psp_id` FROM `tbl_phw` GROUP BY `fk_psp_id`) `phw_count`", "psp_id = `phw_count`.`fk_psp_id`", "left");

