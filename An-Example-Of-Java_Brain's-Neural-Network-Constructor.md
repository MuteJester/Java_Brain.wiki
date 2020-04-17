    public class Main_Dev {

	public static void main(String[] args) throws IOException {
		Java_Brain brain = new Java_Brain();
		brain.Load_CSV_File("G.csv");
		
		Training_Data xor = new Training_Data();
		xor.Load_Columns_As_Data(brain, new int[] {1, 2},new int[] {3});


		Neural_Net network = new Neural_Net(new int[] {2,6,6,6,6,1}, xor, 0.3, -1, 1);
		network.Start_Training(10000);
		
		network.Forward_Data(new double[]{1,1});
		network.Print_Outputs_Neurons();
		
		
		
	}

      }

## Lets Brake Down Each Line

  * __Java_Brain brain = new Java_Brain();__ - in this line we create a new instance of Java_Brain which like we already know will contain all our data and all our machine learning algorithms.

 * __brain.Load_CSV_File("Xor_Examples.csv");__ - in this line we load into our "Brain" a CSV containing all the binary examples of a simple XOR operation.

 * __Training_Data xor = new Training_Data();__ - in this line we create an instance of the 'Training_Data' class which is the class which will handle the specific columns from our "Brain" which we will feed into our neural network.

 * __xor.Load_Columns_As_Data(brain, new int[] {1, 2},new int[] {3});__ - in this line we "load up" our Training_Data instance with the selected columns from of "Brain" ,the Load_Columns_As_Data takes as parameters the following : 1)a Java_Brain instance from which data will be pulled, 2)an array of integers which specify the columns which we want to load into our Training_Data instance ,and finally 3) the columns against which the neural network will compare its output aka the true values .

 * __Neural_Net network = new Neural_Net(new int[] {2,6,6,6,6,1}, xor, 0.3, -1, 1);__ - in this line we create a new instance of Neural_Net which is the class which will construct our neural network , the Neural_Net constructor takes the following parameters: 1) an array on integers which describes the network structure or topology if you will, in our example you can see we pass to the constructor the int array {2,6,6,6,6,1} ,which represent the topology of a fully connected neural network which has 2 input neurons ,two hidden layers of 6 neurons each and one output neuron ,we better understand the topology format by thinking that each two numbers represent the amount of inputs and outputs of the current layer where the first number represent by itself the input layer (the same thing as putting a zero before) .so lets read it all again - we have 2 input neurons with 6 outputs which connect to another set of 6 neurons that also have 6 outputs which similarly have 6 outputs which again connect to another set of 6 neurons which all connect to 1 neuron which is our output neuron (has 6 input and 1 output). 

 * __network.Start_Training(10000);__ - in this line we initiate our neural network and let it learn for 10,000 iterations.

 *  __network.Forward_Data(new double[]{1,1});__  - in this line we are already after the training period of the Neural Network and now its time to test it so we basically want to insert some values into our input neurons and push them trough the network in-order to retrieve the Neural Networks answer, we use the Forward_Data method and pass it a double array with the values that will be inserted and ran trough the trained network ,the order of insertion is the same as the order the data was inserted via the columns in the previous steps ,meaning that the array element at index 0 will go to the up-most neuron (the first neuron ) and so on.

 * __network.Print_Outputs_Neurons();__ and finally we retrieve the values from our output neuron/s after our entry passed through the network.  