Here are the main steps for creating an application with Aventura API:

1. Create a Java frame to render a buffered image.

Here is an example with Java Swing:

		`// Create the frame of the application `
		`JFrame frame = new JFrame("Test Box with Texture");`
		`// Set the size of the frame`
		`frame.setSize(1500,900);`
		
		`// Create the view to be displayed`
		`view = new SwingView(context, frame);`
		
		`// Create a panel and add it to the frame`
		`JPanel panel = new JPanel() {`
			
		    `public void paintComponent(Graphics graph) {`
		    	`graph.drawImage(view.getImageView(), 0, 0, null);`
		    `}`
		`};`
		`frame.getContentPane().add(panel);`
		`frame.setDefaultCloseOperation(WindowConstants.DISPOSE_ON_CLOSE);`
 
		`// Locate application frame in the center of the screen`
		`Dimension dim = Toolkit.getDefaultToolkit().getScreenSize();`
		`frame.setLocation(dim.width/2 - frame.getWidth()/2, dim.height/2 - frame.getHeight()/2);`
		
		`// Render the frame on the display`
		`frame.setVisible(true);`


2. Create the environment of the World
2. 1. Lighting
2. 2. Camera

3. Create the World

3.1 Create Elements

3.2 Modify Elements characteristics

3.3 Generate World


4. Render the scene

4.1 Define rendering characteristics

4.2 Render


Summary of the steps.