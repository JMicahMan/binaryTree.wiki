| Juan Manzanares |
| s188041       	|
|  Binary Tree   	|
| Code Design and Data Structure |

## I. Requirements

1. Description of Problem

	- **Name**: Binary Tree

	- **Problem Statement**: Create a graphical binary tree using AIE_bootstrap
	- **Problem Specifications**: A binary tree is a link list that puts nodes reped by circles on either left or right depending on whether the child node is numerically smaller or larger than the parent node.


2. Input Information
- Insert number(s) into the graphic

3. Output Information
-Prints out the graphics for the BinaryTree

   
4. User Interface Information
	-The user inserts numbers into the box provided to effect the binary tree by either searching for a node, inserting a node, or deleting a node


## II. Design

1. _System Architecture_

**TreeNode**


	+TreeNode(int)
	+~TreeNode
	+hasLeft:bool
	+hasRight:bool
	+getData:int
	+getLeft:TreeNode*
	+getRight:TreeNode*
	+setData(int):void
	+setLeft(TreeNode*):void
	+setRight(TreeNode*):void
	+draw(aie::Renderer2D*, int, int,aie::Font*, bool):void

	-m_value: int
	-m_left: TreeNode*
	-m_right: TreeNode*




**BinaryTree**


	+BinaryTree()
	+~BinaryTree()
	+isEmpty()const:bool
	+insert(int):void
	+remove(int):void
	+find():TreeNode*
	+draw(aie::Renderer2D* renderer, aie::Font*, TreeNode*):void

	-findNode(int, TreeNode**, TreeNode**):bool
	-draw(Aie::Renderer2D*, TreeNode*, int, int, int, aie::Font*, TreeNode*):void
	-m_pRoot: TreeNode*




**binaryApp**


	+startup()overide:bool
	+shutdow()overide:void
	+update(float)overide:void
	+draw()overide:void

	-m_binaryTree:BinaryTree
	-m_selectedNode:TreeNode*




2. _User Interface GIF_

- https://media.giphy.com/media/kFlli9n7ginIp61LN6/giphy.gif

1. _Object Information_
 	- Class
    	-  **Name**: BinaryTree
        	-  Description: Hold's the functions that are to be used in the binary tree
        	- Base Class: TreeNode
        	- **Attributes**:
            	- Name: m_pRoot
                	- Description: The first node in the tree
                	- Type: TreeNode
                	- Range of Acceptable Values:int values

        	- **Operations**:
            	- Prototype: const isEmpty(): bool
                	- Description: Checks to see if the tree is empty
                	- Pre-Condition: N/A
                	- Post-Condition: is either true or false
                	- Visibility: Public

           - **Operations**:
            	- Prototype: insert(int a_nValue): void
                	- Description: Inserts new node into the binary tree
                	- Pre-Condition: N/A
                	- Post-Condition: There will be a new node in the binary tree
                	- Visibility: Public 
                    
           - **Operations**:
            	- Prototype: remove(int a_nValue): void
                	- Description: Removes an existing node in the binary tree
                	- Pre-Condition: The node the user wishes to remove must exist in the binary tree
                	- Post-Condition: The node the user wishes to remove will no longer be in the binary tree
                	- Visibility: Public 

           - **Operations**:
            	- Prototype: find (int a_nValue): TreeNode
                	- Description: finds the selected node in the binary tree
                	- Pre-Condition: The node must exist in the binary tree
                	- Post-Condition: the selected node will be highlighted on the binary tree's graphic
                	- Visibility: Public 

           - **Operations**:
            	- Prototype: draw(aie::Renderer2D* renderer,aie:: Font* g_systemFont, TreeNode* selected = nullptr):void
                	- Description: Draws the graphics
                	- Pre-Condition: a command to either insert or remove nodes must be made
                	- Post-Condition: graphics for the binary tree are drawn onto the screen
                	- Visibility: Public                                   
   - Class
    	-  **Name**: BinaryApp
        	-  Description: Hold the data for the code that deals with the basics of the program such as starting up, shutting down, or updating the screen with each command
        	- Base Class: BinaryTree
        	- **Attributes**:
            	- Name: m_binaryTree
                	- Description: N/A
                	- Type: BinaryTree
                	- Range of Acceptable Values:int values                      
            	- Name: m_selectedNode
                    - Description: N/A
                    - Type: TreeNode
                    - Range of Acceptable Values: int values
            - **Operations**:
            	- Prototype: startup() override: bool
                	- Description: startup the program
                	- Pre-Condition: program not running
                	- Post-Condition: program is now running
                	- Visibility: Public     
            - **Operations**:
            	- Prototype: shutdown() override: void
                	- Description: shuts down the program
                	- Pre-Condition: program is running
                	- Post-Condition: program is now not running
                	- Visibility: Public  
            - **Operations**:
            	- Prototype: shutdown() override: void
                	- Description: shuts down the program
                	- Pre-Condition: program is running
                	- Post-Condition: program is now not running
                	- Visibility: Public
            - **Operations**:
            	- Prototype: update(float deltaTime) override: void
                	- Description: updates the graphic when a new command is entered
                	- Pre-Condition: program is running
                	- Post-Condition: program now has graphic corrisponding with the previous command
                	- Visibility: Public 
            - **Operations**:
            	- Prototype: hasLeft (): bool
                	- Description: checks if binary tree branch has a right
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public                   
            - **Operations**:
            	- Prototype: hasLeft (): bool
                	- Description: checks if binary tree branch has a left
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public
            - **Operations**:
            	- Prototype: getData (): int
                	- Description: returns the data in a node
                	- Pre-Condition: must have a node to get data from
                	- Post-Condition: N/A
                	- Visibility: Public   
            - **Operations**:
            	- Prototype: getLeft (): TreeNode
                	- Description: get's the data in the left node
                	- Pre-Condition: must have a left branch
                	- Post-Condition: N/A
                	- Visibility: Public
            - **Operations**:
            	- Prototype: getRight (): TreeNode
                	- Description: get's the data in the left node
                	- Pre-Condition: must have a right branch
                	- Post-Condition: N/A
                	- Visibility: Public 
            - **Operations**:
            	- Prototype: setData (): void
                	- Description: sets the data for a new node
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public       
            - **Operations**:
            	- Prototype: setLeft (): void
                	- Description: sets the data for a new node
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public



    - Class
        -  **Name**: TreeNode
        	-  Description: Holds the data for creating the nodes that make up the binary tree
        	- Base Class: BinaryTree
        	- **Attributes**:
            	- Name: m_value
                - Description: the value that is stored in the nodes
                - Type: int
                - Range of Acceptable Values:int values
               
            - **Attributes**:
            	- Name: m_left
                - Description: the node that's on the left
                - Type: TreeNode
                - Range of Acceptable Values:int values  
            - **Attributes**:
            	- Name: m_right
                - Description: the node that's on the right
                - Type: TreeNode
                - Range of Acceptable Values:int values   
			- **Operations**:
            	- Prototype: hasLeft (): bool
                	- Description: checks if binary tree branch has a left
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public  
			- **Operations**:
            	- Prototype: hasRight (): bool
                	- Description: checks if binary tree branch has a right
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public  
			- **Operations**:
            	- Prototype: getData (): bool
                	- Description: gets the Data in node
                	- Pre-Condition: a node must exist
                	- Post-Condition: N/A
                	- Visibility: Public  
			- **Operations**:
            	- Prototype: getData (): bool
                	- Description: gets the Data in node
                	- Pre-Condition: a node must exist
                	- Post-Condition: N/A
                	- Visibility: Public  
			- **Operations**:
            	- Prototype: getLeft (): TreeNode
                	- Description: gets the Data on the left branch of the parent node
                	- Pre-Condition: a parent node and left branch must exist
                	- Post-Condition: N/A
                	- Visibility: Public  
			- **Operations**:
            	- Prototype: getRight (): TreeNode
                	- Description: gets the Data on the right branch of the parent node
                	- Pre-Condition: a parent node and left branch must exist
                	- Post-Condition: N/A
                	- Visibility: Public	
			- **Operations**:
            	- Prototype: setData (): void
                	- Description: puts data into a made node
                	- Pre-Condition: a node must have been made but not yet assigned a value
                	- Post-Condition: node now has a value
                	- Visibility: Public
			- **Operations**:
            	- Prototype: setLeft (): void
                	- Description: puts data into a made node left of the parent
                	- Pre-Condition: a node left of the parent must have been made but not yet assigned a value
                	- Post-Condition: node left of the parent now has a value
                	- Visibility: Public	
			- **Operations**:
            	- Prototype: setRight (): void
                	- Description: puts data into a made node left of the parent
                	- Pre-Condition: a node right of the parent must have been made but not yet assigned a value
                	- Post-Condition: node right of the parent now has a value
                	- Visibility: Public									


## III Implementation Documentation

**binaryApp.h**
```c++
#pragma once

#include "Application.h"
#include "binaryTree.h"
#include "Font.h"






class binaryApp : public aie::Application {



public:

	

	bool startup() override;
	void shutdown() override;

	void update(float deltaTime) override;
	void draw() override;



protected:
	BinaryTree m_binaryTree;
    TreeNode* m_selectedNode;
	aie::Renderer2D*	m_2dRenderer;
	aie::Font*			g_systemFont;
	
};



```

**binaryApp.cpp**
```c++
#include "binaryApp.h"
#include "Input.h"
#include "imgui.h"





aie::Font* g_systemFont = nullptr;

bool binaryApp::startup()
{
	m_2dRenderer = new aie::Renderer2D();
	g_systemFont = new aie::Font("./font/consolas.ttf", 32);
	return true;
}

void binaryApp::shutdown()
{	
	delete m_2dRenderer;
}

void binaryApp::update(float deltaTime)
{
	aie::Input* input = aie::Input::getInstance();

	static int value = 0;
	ImGui::InputInt("Value", &value);

	if (ImGui::Button("Insert", ImVec2(50, 0)))
	{
		m_binaryTree.insert(value);
		m_selectedNode = m_binaryTree.find(value);
	}

	if (ImGui::Button("Remove", ImVec2(50, 0)))
	{
		m_binaryTree.remove(value);
	}

	if (ImGui::Button("Find", ImVec2(50, 0)))
	{
		m_selectedNode = m_binaryTree.find(value);
	}

	// exit the application
	if (input->isKeyDown(aie::INPUT_KEY_ESCAPE))
		quit();
}

void binaryApp::draw()
{
	clearScreen();

	m_2dRenderer->begin();

	m_binaryTree.draw(m_2dRenderer,g_systemFont, m_selectedNode);

	m_2dRenderer->drawText(g_systemFont, "press Esc to quit", 0, 0);

	m_2dRenderer->end();

}
```
**treeNode.h**
```c++
#pragma once
#include "Renderer2D.h"
#include "Font.h"




class TreeNode
{
public:
	TreeNode(int value);
	~TreeNode();

	bool hasLeft() { return (m_left != nullptr); }
	bool hasRight() { return (m_right != nullptr); }

	int getData() { return m_value; }
	TreeNode* getLeft() { return m_left; }
	TreeNode* getRight() { return m_right; }

	void setData(int value) { m_value = value; }
	void setLeft(TreeNode* node) { m_left = node; }
	void setRight(TreeNode* node) { m_right = node; }

	void draw(aie::Renderer2D*, int x, int y,aie::Font * g_systemFont, bool selected = false);

private:
	int m_value;

	//node's children
	TreeNode* m_left;
	TreeNode*m_right;
};
```

**treeNode.cpp**
```c++
#include "treeNode.h"
#include <iostream>

extern aie::Font* g_systemFont;

TreeNode::TreeNode(int value)
{
	m_value = value;
	m_left = nullptr;
	m_right = nullptr;
}

TreeNode::~TreeNode()
{
}

void TreeNode::draw(aie::Renderer2D* renderer, int x, int y, aie::Font *g_systemFont, bool selected)
{
	static char buffer[10];

	sprintf_s(buffer, "%d", m_value);

	renderer->setRenderColour(1, 1, 0);
	renderer->drawCircle(x, y, 30);

	if (selected == true)
		renderer->setRenderColour(.5, .5, 0);
	else
		renderer->setRenderColour(0, 0, 0);
	renderer->drawCircle(x, y, 28);

	renderer->setRenderColour(1, 1, 1);
	renderer->drawText(g_systemFont, buffer, x - 12, y - 10);

}

```

**binaryTree.h**
```c++

#pragma once
#include "treeNode.h"



class BinaryTree 
{
	struct Node;
public:
	BinaryTree();
	~BinaryTree();

	bool isEmpty() const;
	void insert(int a_nValue);
	void remove(int a_nValue);
	TreeNode* find(int a_nValue);
	void draw(aie::Renderer2D* renderer,aie:: Font* g_systemFont, TreeNode* selected = nullptr);
private:
	//Find the node with the specified value.
	bool findNode(int a_nSearchValue, TreeNode** ppOutNode,
										TreeNode** ppOutParent);
	void draw(aie::Renderer2D* renderer, TreeNode*, int x, int y,
					int horizontalSpacing,aie::Font* g_systemFont, TreeNode* selected = nullptr);
	//The root node of the tree
	TreeNode* m_pRoot;

```

**binaryTree.cpp**
```c++


#include "binaryApp.h"




BinaryTree::BinaryTree()
{
	m_pRoot = nullptr;
}

BinaryTree::~BinaryTree()
{
}

bool BinaryTree::isEmpty() const
{
	if (m_pRoot == nullptr)
	{
		return true;
	}
	return false;
}

void BinaryTree::insert(int a_nValue) //works
{
	TreeNode* temp;

	if (isEmpty() == true)
	{
		m_pRoot = new TreeNode(a_nValue);
	}
	else if (isEmpty() == false)
	{
		TreeNode* current;
		current = m_pRoot;
		TreeNode* parent;
		parent = current;
		while (current != nullptr)
		{
			if (current->getData() > a_nValue)
			{
				parent = current;
				current = current->getLeft();
				
			}
			else if (current->getData() < a_nValue)
			{
				parent = current;
				current = current->getRight();
			}
			else
			{
				return;
			}
		}
		if (parent->getData() > a_nValue)
		{
			temp = new TreeNode(a_nValue);
			parent->setLeft(temp);
		}
		else
		{
			temp = new TreeNode(a_nValue);
			parent->setRight(temp);
		} 
	}
}

void BinaryTree::remove(int a_nValue)
{
	
	TreeNode * current;
	current = m_pRoot;
	TreeNode * parent;
	parent = m_pRoot;
	TreeNode ** ppOutNode;
	ppOutNode = &current;
	TreeNode ** ppOutParent;
	ppOutParent = &parent;

	

	if (findNode(a_nValue, ppOutNode, ppOutParent) == true)
	{
		TreeNode *minimum = *ppOutNode;
		TreeNode *minimumParent = *ppOutParent;
		
		if (current->hasRight())
		{
			if (minimum->hasRight())
			{
				minimumParent = minimum;
				minimum = minimum->getRight();
			}
			while (minimum->hasLeft())
			{
				minimumParent = minimum;
				minimum = minimum->getLeft();

			}
			current->setData(minimum->getData());
			if (minimumParent->getLeft() == minimum)
			{
					minimumParent->setLeft(minimum->getRight());
			}
			else if (minimumParent->getRight() == minimum)
			{
				{
					minimumParent->setRight(minimum->getRight());
				}
			}
			delete minimum;
		}

		else
		{
			if (parent->getLeft() == current)
			{
					parent->setLeft(current->getLeft());
			}

			else if (parent->getRight() == current)
			{
				
				{
					parent->setRight(current->getLeft());
				}
			}

			else if (m_pRoot == current)
			{
				
					m_pRoot = (current->getLeft());
			}
			delete current;
			current = nullptr;
		}

	
	}



}

TreeNode * BinaryTree::find(int a_nValue)
{
	TreeNode *current = m_pRoot;
	while (current != nullptr)
	{

		if (current->getData() == a_nValue)
		{
			return current;
		}
		else if (current->getData() > a_nValue)
		{
			current = current->getLeft();
		}
		else if (current->getData() < a_nValue)
		{
			current = current->getRight();
		}
	}
}

void BinaryTree::draw(aie::Renderer2D* renderer, aie::Font* g_systemFont, TreeNode* selected)
{
	draw(renderer, m_pRoot, 640, 680, 640,g_systemFont, selected);
}












bool BinaryTree::findNode(int a_nSearchValue, TreeNode ** ppOutNode, TreeNode ** ppOutParent)
{


	while (*ppOutNode != nullptr)
	{
		 
		if (a_nSearchValue == (*ppOutNode)->getData()) //checks to see if the node is the node we are looking for
		{
			return true;
		}

		else if (a_nSearchValue < (*ppOutNode)->getData()) // checks to see if tge node is greater than what we're looking for and sends us down the left branch if true
		{
			if ((*ppOutNode)->hasLeft())
			{
				*ppOutParent = (*ppOutNode);
				*ppOutNode = (*ppOutNode)->getLeft();
			}
			else
			{
				return false;
			}
		}

		else if (a_nSearchValue >(*ppOutNode)->getData()) // checks to see if tge node is less than what we're looking for and sends us down the right branch if true
		{
			if ((*ppOutNode)->hasRight())
			{
				*ppOutParent = (*ppOutNode);
				*ppOutNode = (*ppOutNode)->getRight();
			}

		}


	}
	return false;
}




void BinaryTree::draw(aie::Renderer2D* renderer, TreeNode* pNode, int x, int y,
	int horizontalSpacing, aie::Font* g_systemFont, TreeNode* selected)
{
	horizontalSpacing /= 2;

	if (pNode) {
		if (pNode->hasLeft())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x - horizontalSpacing, y - 80);
			draw(renderer, pNode->getLeft(), x - horizontalSpacing,
				y - 80, horizontalSpacing,g_systemFont, selected);
		}

		if (pNode->hasRight())
		{
			renderer->setRenderColour(1, 0, 0);
			renderer->drawLine(x, y, x + horizontalSpacing, y - 80);
			draw(renderer, pNode->getRight(), x + horizontalSpacing,
				y - 80, horizontalSpacing, g_systemFont, selected);
		}
		pNode->draw(renderer, x, y, g_systemFont,(selected == pNode));
	}
}

```

**main.cpp**
```c++
#include "binaryApp.h"


int main() {
	
	// allocation
	auto app = new binaryApp();

	// initialise and loop
	app->run("AIE", 1280, 720, false);

	// deallocation
	delete app;

	return 0;
}
```