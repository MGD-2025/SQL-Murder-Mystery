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

