Welcome to the Code-Bullshit wiki!

sub EVENT_SPAWN
{
	my $nn = $npc->GetCleanName();
	my $nid = $npc->GetNPCTypeID();
	
	my @minibosses = ( 
		2000056,  # Cliknar_Jailor
		485046,  # Task_Master
	);
}

sub EVENT_SPAWN {
	my $nn = $npc->GetCleanName();
	
	if($nn=~/overlord|defector|bearer|watcher|skirmish|warbringer|captive|slave|attacker|escapist|sympathizer/i){
		
		plugin::EZSetRoambox(
            10, # Roam range (each time timer triggers)
            13, # Total box size all directions
            plugin::RandomRange(2, 8), # Min delay
            plugin::RandomRange(2, 8) # Max Delay
        );
		}
		
	if($nn=~/thule|disciple/i){
		
		plugin::EZSetRoambox(
            5, # Roam range (each time timer triggers)
            9, # Total box size all directions
            plugin::RandomRange(1, 8), # Min delay
            plugin::RandomRange(1, 8) # Max Delay
        );
		}		
}

sub EVENT_COMBAT {
	my $nn = $npc->GetCleanName();
	
	if($combat_state == 1|$nn=~/tae/i) {
		quest::say("I will regain my honor.");
	}
}

sub EVENT_SPAWN {
	my $nn = $npc->GetCleanName();
	
	if($nn=~/Cliknar Jailor/i){
		quest::shout("You will never leave this place!");
	}
}

sub EVENT_SPAWN {
	my $nn = $npc->GetCleanName();
	
	if($nn=~/Task Master/i){
		quest::shout("You will remain on task!");
	}
}
	
sub EVENT_DEATH_COMPLETE1 
{
	my @escapist = (485015,485016,485017,485018,485019);
	my $nid = $npc->GetNPCTypeID();
	if($nid ~~ @escapist) # chance to spawn miniboss on escapist death
	{
		if(int(rand 100) < 100) # 100% chance to trigger
		{
			my ($x, $y, $z) = ($npc->GetX(), $npc->GetY(), $npc->GetZ());
			my $spawn = int(rand 100);
			if($spawn > 100) { quest::spawn(2000056,0,0,$x,$y,$z,0); quest::shout("You will never leave this place."); } # Cliknar_Task_Master shit talk
			# elsif($spawn > 50) { quest::spawn(2701004,0,0,$x,$y,$z,0); quest::say("You found my rare loot! Don't steal it!"); } # Rare Chest (35%)
			else
			{
				my @minibosses = (2000056);
				my $mini = $minibosses[rand @minibosses];
				quest::spawn2($mini, 0, 0, $x, $y, $z+5, 0);
			}
		}
	}	
}

sub EVENT_DEATH_COMPLETE2 
{
	my @bugs = (485047, 485048, 485056, 485058, 485060, 485067);
	my $nid = $npc->GetNPCTypeID();
	if($nid ~~ @bugs) # chance to spawn miniboss on escapist death
	{
		if(int(rand 100) < 100) # 100% chance to trigger
		{
			my ($x, $y, $z) = ($npc->GetX(), $npc->GetY(), $npc->GetZ());
			my $spawn = int(rand 100);
			if($spawn > 100) { quest::spawn(485052,0,0,$x,$y,$z,0); quest::shout("Get back on task weakling"); } # Cliknar_Task_Master shit talk
			# elsif($spawn > 50) { quest::spawn(2701004,0,0,$x,$y,$z,0); quest::say("You found my rare loot! Don't steal it!"); } # Rare Chest (35%)
			else
			{
				my @minibosses = (485052);
				my $mini = $minibosses[rand @minibosses];
				quest::spawn2($mini, 0, 0, $x, $y, $z+5, 0);
			}
		}
	}	
}
