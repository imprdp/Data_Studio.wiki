CASE 
WHEN (  
( Source = "facebook" AND Medium = "(not set)" ) OR 
( Source = "facebook.com" AND Medium = "referral" ) OR 
( Source = "facebook" AND Medium = "fb_wall" ) OR 
( Source = "l.facebook.com" AND Medium = "referral" ) OR 
( Source = "Facebook" AND Medium = "FB_Wall" ) OR 
( Source = "social" AND Medium = "fb_wall_aud_organic" ) OR 
( Source = "social" AND Medium = "fb_groups_aud_organic" ) 
) 
THEN "Facebook" 

WHEN ( 
( Source = "pinterest" AND Medium = "(not set)" ) OR 
( Source = "pinterest.com" AND Medium = "referral" ) OR 
( Source = "social" AND Medium = "pinterest_aud_organic" ) OR 
( Source = "in.pinterest.com" AND Medium = "referral" ) OR 
( Source = "pinterest.com" AND Medium = "social" ) 
) 
THEN "Pinterest" 

WHEN ( 
Source = "gplus" AND Medium = "(not set)" 
) 
THEN "G+" 

WHEN ( 
( Source = "twitter" AND Medium = "(not set)" ) OR 
( Source = "social" AND Medium = "twitter_aud_organic" ) 
) 
THEN "Twitter" 

ELSE "Others" END