// Primero relacionamos las tablas get_fit_now_check_in y get_fit_now_member por el ID 

select * from get_fit_now_check_in
join get_fit_now_member on get_fit_now_member.id = get_fit_now_check_in.membership_id;

// Relacionamos las tablas interview, person y facebook_event_checkin por ID

select * from person 
join interview on interview.person_id = person.id
join facebook_event_checkin on facebook_event_checkin.person_id = person.id;
              

// Hemos relacionado las tablas y nos quedan tres resultados: 
select * from get_fit_now_check_in
join get_fit_now_member on get_fit_now_member.id = get_fit_now_check_in.membership_id
join person on person.id = get_fit_now_member.id
join drivers_license on person.license_id = drivers_license.id
join income on income.ssn = person.ssn
group by person.name;


// Relacionamos TODAS las tablas entre sí, y nos da una persona: Valentine Jarmon
select * from get_fit_now_check_in
join get_fit_now_member on get_fit_now_member.id = get_fit_now_check_in.membership_id
join person on person.id = get_fit_now_member.id
join interview on interview.person_id = person.id
join facebook_event_checkin on facebook_event_checkin.person_id = person.id
join drivers_license on person.license_id = drivers_license.id
join income on income.ssn = person.ssn
join crime_scene_report on crime_scene_report.date = facebook_event_checkin.date 
group by person.name order by person.name asc;

//Nos dice que NO es el asesino, cambiamos las relaciones pero nos sale el mismo: Valentine Jarmon
select * from person
join get_fit_now_member on get_fit_now_member.id = person.id
join facebook_event_checkin on person.id = facebook_event_checkin.person_id
join interview on interview.person_id = person.id
join get_fit_now_check_in on get_fit_now_check_in.membership_id = get_fit_now_member.id
join drivers_license on person.license_id = drivers_license.id
join income on income.ssn = person.ssn
group by person.name order by person.name asc

// Estábamos mal encaminados. 
Hemos filtrado la  crime_scene_report por el día del asesinato y la ciudad
select * from crime_scene_report where date= 20180115 and city like 'SQL City'

//Filtramos por city, date y type y salen todos los testigos  
select person.name, crime_scene_report.date, crime_scene_report.description, 
crime_scene_report.city
from facebook_event_checkin
join crime_scene_report on crime_scene_report.date = facebook_event_checkin.date
join person on person.id = facebook_event_checkin.person_id
where facebook_event_checkin.date = 20180115 and city like 'SQL City' and type='murder';

//Interviws de las personas:
select person.name, crime_scene_report.date, crime_scene_report.description, 
crime_scene_report.city, interview.transcript
from facebook_event_checkin
join crime_scene_report on crime_scene_report.date = facebook_event_checkin.date
join person on person.id = facebook_event_checkin.person_id
join interview on interview.person_id = person.id 
where facebook_event_checkin.date = 20180115 and city like 'SQL City' and type='murder';


//I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W".

Filtramos por esos datos:

select * from drivers_license 
join person on person.license_id = drivers_license.id
where plate_number like '%H42W%'


select person.name,drivers_license.plate_number  from drivers_license 
join person on person.license_id = drivers_license.id
join get_fit_now_member on get_fit_now_member.person_id = person.id
join get_fit_now_check_in on get_fit_now_check_in.membership_id =get_fit_now_member.id
where plate_number like '%H42W%' and get_fit_now_member.id like '%48Z%';

TENEMOS AL ASESINO!!!!!!!!!!!!!!!!!!!!!!!!!!1: 
Jeremy Bowers
