1. data processing framework: use hadoop/spark to build a spanning tree from a edge list; synthetic data generator
   * estimate: 4 weeks, March 7

2. algorithm: H3 algorithm implementation in python, it takes a spanning tree and give each node a coordinate (as I read the paper, I think this part takes most time)
   * estimate: 5 - 6 weeks, April 15

3. visualize in python matplotlib
   * estimate: 1.5 weeks, April 25

4. documentation: readme, paper, slides, demo
   * estimate: 1.5 week, May 10

  **--- If time permits, we move forward ---**

5. json dump the coordinates and visualize in D3.js, matplotlib cannot fluently scale/rotate (~10 fps) for more than 10 thousand nodes. 
   * estimate: 2.5 weeks

6. automation: data preprocessing & validation, build tree, h3, visualization
   * estimate: 2 weeks

7. Django server to host this web app online
   * estimate: 2 weeks