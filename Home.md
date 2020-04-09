CREATE DEFINER = `root`@`%` PROCEDURE `NewProc`(in date datetime,in count int)
BEGIN

DECLARE v_i int unsigned DEFAULT 1;
DECLARE p_i int unsigned DEFAULT 0;
	DECLARE p_money int(11);
	DECLARE p_number int(11);
  DECLARE p_name VARCHAR(20);
	DECLARE done INT DEFAULT FALSE;

	DECLARE prizes CURSOR FOR SELECT money,number,name from game_prize where state=0 and group_id=0;
	DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = true;

    WHILE v_i <= count DO
				
				OPEN prizes;
			 
						loop_label : LOOP
						set done=false;
						FETCH prizes into p_money,p_number,p_name;
							IF done THEN
								LEAVE loop_label;
							END IF;
							SET p_i = 0;
							WHILE p_i < p_number DO
							
									INSERT INTO game_pools(group_id, money, name, prize_id, time) VALUES ('0', p_money,p_name, '0', date);
							SET p_i = p_i+1;
							
							END WHILE;
							
							
							
				    END LOOP loop_label;
						
        CLOSE prizes;


				set date =  date_add(date,interval 1 day);
        SET v_i = v_i+1;
    END WHILE;

end;


