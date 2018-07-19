
# database/factory/modelfactory.php
`$factory->define(App\Project::class, function (Faker\Generator $faker) {

    return [
		'title' =>$faker->realText($maxNbChars = 100),
		'description' =>$faker->text,
		'date_limit' =>$faker->date($format = 'Y-m-d', $max = 'now'),
		'date_start' =>$faker->date($format = 'Y-m-d', $max = 'now'),
		'date_end' =>$faker->date($format = 'Y-m-d', $max = 'now'),
		'deplacement' =>  $faker->boolean,
		'stat' =>      $faker->randomElement(['en-cours','close']),
		'comment' =>  $faker->text,
    ];
});`

## seeders...

`$tasks = factory(App\Task::class, 3)->make();


		for ($i=0; $i < 3; $i++) { 
			$tasks[$i]->save();
		}
        $projects = factory(App\Project::class, 5)->make();


	    for ($i=0; $i < 3; $i++) { 
	    	$projects[$i]->save();
	    }`

