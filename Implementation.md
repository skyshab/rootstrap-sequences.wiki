The Rootstrap Sequences module allows you to create a "previous/next" type interface within sections in the customizer control panel. 

## Create a Sequence

There are two different ways to create sequences. In order for the sequences to be created successfully, the panels and sections need to have already been created within 'customize_register' when defining the sequences. To ensure that this has already happened, there is a filter available that fires after the Rootstrap hooks for adding panels and sections. 

To create a new sequence group using the filter:

```
add_filter('rootstrap/sequences', function($sequences){
    
    // Add a new sequence group
    $sequences[] = [

        // The sequences group title
        'title' => __('My Tabs Title', 'my-project'),

        // An array of sections to be added to the sequences group
        'sections' => [

            // the section id
            'my-section' => [ 

                // the text that displays in the sequence
                'label' => __('Section 1', 'my-project'),

                // should the section be hidden in the panel?
                'hide' => false 
            ],

            // the section id
            'my-other-section' => [

                // the text that displays in the sequence 
                'label' => __('Section 2', 'my-project'), 

                // should the section be hidden in the panel?
                'hide' => true 
            ],
        ]
    ];

    return $sequences;
});

```
If you'd prefer to create the panel, sections, controls and tabs all in one place rather than using the filter, you can also create a new tabs group with the Rootstrap\Tabs\Sequences class directly:

```
use Rootstrap\Sequences\Sequences;
use WP_Customize_Preview;

// Inside a customize_register callback,
// after creating panels, sections, controls, etc
$my_tabs = new Sequences( WP_Customize_Preview $manager, [

    // The sequences group title
    'title' => __('My Sequences Title', 'my-project'),

    // An array of sections to be added to the sequences group
    'sections' => [

        // the section id
        'my-section' => [ 

            // the text that displays in the sequence
            'label' => __('Section 1', 'my-project'),

            // should the section be hidden in the panel?
            'hide' => false 
        ],

        // the section id
        'my-other-section' => [

            // the text that displays in the sequence
            'label' => __('Section 2', 'my-project'), 

            // should the section be hidden in the panel?
            'hide' => true 
        ],
    ]
]);
```
## Parameters

The key for each section in the sections array is the section id that you want to be in the sequence group.

The 'hide' value is a boolean that determines if the section is visible in the panel.

By default, the navigation is oriented such that the "next" navigation is on the right and the "previous" on the left. This order can be reversed by defining "reverse" as true.

The sequence navigation bar has arrows for navigating through the sequence. To add a 'previous' and 'next' label, define these values in the array. 