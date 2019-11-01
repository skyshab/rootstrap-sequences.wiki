The Rootstrap Sequences module allows you to create a "previous/next" type interface within sections in the customizer control panel. 

## Create a Sequence

There are two different ways to create sequences. In order for the sequences to be created successfully, the panels and sections need to have already been created within 'customize_register' when defining the sequences. To ensure that this has already happened, there is a filter available that fires after the Rootstrap hooks for adding panels and sections. 

To create a new sequence group using the filter:

```
add_filter('rootstrap/sequences', function($sequences){
    
    // Add a new sequence group
    $sequences[] = [

        // The sections to add to the sequence group
        'sections' => [
            'my-section' => [],
            'my-other-section' => [
                'hide' => true 
            ],
            'another-section'  => [
                'hide' => true 
            ],
        ],
          
        // Should the direction of prev/next be reversed?
        'reverse' => false,

        // Previous label
        'previous' => __("PREV", 'my-project'),

        // Next label
        'next' => __("NEXT", 'my-project')        
    ];

    return $sequences;
});

```
If you'd prefer to create the panel, sections, controls and tabs all in one place rather than using the filter, you can also create a new Sequence group with the Rootstrap\Sequence class directly:

```
use Rootstrap\Sequences\Sequence;
use WP_Customize_Preview;

// Inside a customize_register callback,
// after creating panels, sections, controls, etc
$my_tabs = new Sequence( WP_Customize_Preview $manager, [

    // The sections to add to the sequence group
    'sections' => [
        'my-section' => [],
        'my-other-section' => [
            'hide' => true 
        ],
        'another-section'  => [
            'hide' => true 
        ],
    ],
          
    // Should the direction of prev/next be reversed?
    'reverse' => false,

    // Previous label
    'previous' => __("PREV", 'my-project'),

    // Next label
    'next' => __("NEXT", 'my-project')         
]);
```
## Parameters

The key for each section in the sections array is the section id that you want to be in the sequence group.

The 'hide' value is a boolean that determines if the section is visible in the panel.

By default, the navigation is oriented such that the "next" navigation is on the right and the "previous" on the left. This order can be reversed by defining "reverse" as true.

The sequence navigation bar has arrows for navigating through the sequence. To add a 'previous' and 'next' label, define these values in the array. 

If you wish each section to have a unique label rather than just an arrow or "prev" "next" etc, you can assign a label. 

```
    'my-section' => [
        'hide' => false,
        'label' => __('my custom label', 'my-project')
    ]
```