##### Properties of Pulley-Rope Systems
* For a mass-less pulley
  * [ref] [Pulleys (OpenStax CNX)](http://cnx.org/contents/55cad73a-1c7a-4924-a556-473cba16e0a6@20/Pulleys)
  * Mass-less pulley is characterized by the fact that it does not affect the magnitude of tension in the string. It means that tensions in the string on either side of the pulley remains same. In general, **a "mass-less" pulley changes the direction of force (tension) without any change in magnitude**.
* For a pulley of finite mass
  * [ref] [Pulley in Rolling (OpenStax CNX)](http://cnx.org/contents/b93609b0-87f0-4bd0-9dce-b27ed2c50376@3/Pulley-in-rolling)
  * A pulley of finite mass, on the other hand, may rotate, fulfilling the condition of rolling. In this case, the length of rope/string released from the pulley is equal to the distance covered by a point on the rim.
  * **If the rolling is accelerated, there is friction between the pulley surface and the string/rope**, passing over it, enabling the pulley to accelerate/decelerate in rotation.
  * Evidently, **the acceleration of pulley of finite mass will be associated with a net force on the pulley**. This, in turn, means that the tension in the string are not same as in the case of "mass-less" pulley.
* For a moving pulley
  * [ref] [Working with Moving Pulleys (OpenStax CNX)](http://cnx.org/contents/533b91f5-e85c-4e59-b136-12c1bd5c4322@6/Working-with-moving-pulleys)
  * Moving pulley differs to static pulley in one important respect. The displacements of pulley and block, which is attached to the string passing over it, may not be same.
  * The accelerations of the blocks connected with a single string passing over a static pulley has equal magnitudes of accelerations, which are oppositely directed. **This sense of oppositely directed acceleration, however, is not valid with moving pulley**.

## Dragging by Tethered Robot

##### Problem Statement
* Figure 1

![Figure 1](https://github.com/sangwook236/general-development-and-testing/wiki/images/Tethered_Robot_fig1.png)

* Assumptions
  * Torques exerted on the object by drag or friction forces can be ignored.
  * The mass of the rope is even less than the mass of the object.
  * The rope is inextensible.
  * There is no slipping between the pulley and the rope.
  * The boat moves along constant direction.
  * The object moves along constant direction.

-----

##### Simple Case

* Figure 3

![Figure 3](https://github.com/sangwook236/general-development-and-testing/wiki/images/Tethered_Robot_fig3.png)

Assuming: ![assumption 0](http://latex.codecogs.com/gif.latex?%5Ctheta_L%20%3D%20%5Cpi/2%2C%20%5Ctheta_R%20%3D%20%5Cpi/2%2C%20%5Ctheta_B%20%3D%200%2C%20F_B) is given

* For the rope
  * 1) ![assumption 1](http://latex.codecogs.com/gif.latex?T_L%20%5Cleq%20F_%7BM_L%7D%20%3D%20%5Cmu_%7Brope_%7Bstatic%7D%7D%20%5Ccdot%20%28m_L%20-%5CDelta%20m%20%5Ccdot%20t%29%20%5Ccdot%20g)
  * 2) ![assumption 2](http://latex.codecogs.com/gif.latex?F_%7BM_R%7D%20%3D%20%5Cmu_%7Brope_%7Bkinetic%7D%7D%5Ccdot%20%28M_R&plus;%5CDelta%20m%20%5Ccdot%20t%29%5Ccdot%20g)
  * 3) ![assumption 3](http://latex.codecogs.com/gif.latex?F_B%20%3D%20F_%7BM_R%7D%20&plus;%20T_R)
* For the object
  * 4) ![assumption 4](http://latex.codecogs.com/gif.latex?F_D%20%3D%20%5Cmu_%7Bobject%7D%5Ccdot%20M_O%5Ccdot%20g)
  * 5) ![assumption 5](http://latex.codecogs.com/gif.latex?M_O%20%5Ccdot%20a_O%20%3D%20T_R&plus;%20T_L%20-%20F_D)
  * 6) ![assumption 6](http://latex.codecogs.com/gif.latex?I_O%20%5Cddot%20%5Ctheta_O%20%3D%20r_O%20T_R%20-%20r_O%20T_L)
* If we know ![assumption 7](http://latex.codecogs.com/gif.latex?F_B), then we can get ![assumption 8](http://latex.codecogs.com/gif.latex?T_R) from Eq 3.
* If the object has a constant velocity, then we can get ![assumption 9](http://latex.codecogs.com/gif.latex?T_R%20%3D%20T_L)
* Otherwise, if we can use ![assumption 10](http://latex.codecogs.com/gif.latex?a%20%3D%20%5Calpha%20*r), ![assumption 11](http://latex.codecogs.com/gif.latex?T_R%20-%20T_L%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20%5Ccdot%20M_o%20%5Ccdot%20a)
* We know ![assumption 12](http://latex.codecogs.com/gif.latex?a) and ![assumption 13](http://latex.codecogs.com/gif.latex?T_R). Then, we can get ![assumption 14](http://latex.codecogs.com/gif.latex?T_L).

-----

##### Simple Case (derived by Sang-Wook Lee)

* Figure 4

![Figure 4](https://github.com/sangwook236/general-development-and-testing/wiki/images/Tethered_Robot_fig4.png)

Problem #1 (original problem)

* For the pulley(object)
  * (eqn 1) ![equation 1](http://latex.codecogs.com/gif.latex?F_D%20-%20T_L%20-%20T_R%20%3D%20m_O%20%5Ccdot%20a_O)
  * (eqn 2) ![equation 2](http://latex.codecogs.com/gif.latex?r_O%20%5Ccdot%20T_L%20-%20r_O%20%5Ccdot%20T_R%20%3D%20I_O%20%5Ccdot%20%5Calpha_O)
* For the left end of the rope
  * (eqn 3) ![equation 3](http://latex.codecogs.com/gif.latex?T_L%20-%20F_L%20%3D%20m_L%20%5Ccdot%20a_L)
* For the right end of the rope
  * (eqn 4) ![equation 4](http://latex.codecogs.com/gif.latex?T_R%20&plus;%20F_R%20-%20F_B%20%3D%20m_R%20%5Ccdot%20a_R)
* Knowns
  * (eqn 5) ![equation 5](http://latex.codecogs.com/gif.latex?F_D%20%3D%20%5Cmu_O%20%5Ccdot%20m_O%20%5Ccdot%20g)
  * (eqn 6) ![equation 6](http://latex.codecogs.com/gif.latex?F_L%20%3D%20%5Cmu_L%20%5Ccdot%20m_L%20%5Ccdot%20g)
  * (eqn 7) ![equation 7](http://latex.codecogs.com/gif.latex?F_R%20%3D%20%5Cmu_R%20%5Ccdot%20m_R%20%5Ccdot%20g)
* Givens
  * ![given 1](http://latex.codecogs.com/gif.latex?F_B)
* The number of unknowns = 6 &rarr; ![unknown 1](http://latex.codecogs.com/gif.latex?a_O%2C%20%5Calpha_O%2C%20a_L%2C%20a_R%2C%20T_L%2C%20T_R)
* The number of equations = 4

* Constraint #1
  * Assume that the left end of the rope is fixed (![constraint](http://latex.codecogs.com/gif.latex?v_L%20%3D%20a_L%20%3D%200))
    * (eqn 8) ![equation 8](http://latex.codecogs.com/gif.latex?a_L%20%3D%200)
* Constraint #2
  * Assume that the rope is inextensible
    * (eqn 9) ![equation 9](http://latex.codecogs.com/gif.latex?l_L%20&plus;%20r_O%20%5Ccdot%20%28%5Ctheta_L%20&plus;%20%5Ctheta_R%29%20&plus;%20l_R%20%3D%20l%20%5CLongrightarrow%20%5Cdot%20l_L%20&plus;%20%5Cdot%20l_R%20%3D%200%20%5CLongrightarrow%20%5Cddot%20l_L%20&plus;%20%5Cddot%20l_R%20%3D%200%20%5CLongleftrightarrow%20a_%7BL/O%7D%20%3D%20-a_%7BR/O%7D)
    * the concept of relative acceleration
* Constraint #3
  * Use capstan equation
    * [ref] [Capstan equation (Wikipedia)](https://en.wikipedia.org/wiki/Capstan_equation)
    * (eqn 10) ![equation 10](http://latex.codecogs.com/gif.latex?T_R%20%3D%20T_L%20%5Ccdot%20e%5E%7B%5Cmu_O%20%5Ccdot%20%5Cleft%28%20%5Ctheta_L%20&plus;%20%5Ctheta_R%20%5Cright%29%7D)

* The solution of problem #1 + constraint #1 + constraint #2
  * (eqn 11) ![equation 11](http://latex.codecogs.com/gif.latex?T_L%20%3D%20F_L) from eqn 3 & 8
    * #unknowns = 4 & #equations = 3
  * (eqn 12) ![equation 12](http://latex.codecogs.com/gif.latex?a_%7BL/O%7D%20%3D%20-a_%7BR/O%7D%20%5CLongleftrightarrow%20a_L%20-%20a_O%20%3D%20-%28a_R%20-%20a_O%29%20%5CLongleftrightarrow%20a_R%20%3D%202%20%5Ccdot%20a_O) from eqn 8 & 9
    * #unknowns = 4 & #equations = 4
  * Systems of1 linear equations
    * (eqn 1) ![equation 1](http://latex.codecogs.com/gif.latex?F_D%20-%20T_L%20-%20T_R%20%3D%20m_O%20%5Ccdot%20a_O)
    * (eqn 2) ![equation 2](http://latex.codecogs.com/gif.latex?r_O%20%5Ccdot%20T_L%20-%20r_O%20%5Ccdot%20T_R%20%3D%20I_O%20%5Ccdot%20%5Calpha_O)
    * (eqn 3 + 8) ![equation 3+8](http://latex.codecogs.com/gif.latex?T_L%20-%20F_L%20%3D%20m_L%20%5Ccdot%20a_L%20%3D%200)
    * (eqn 4 + 12) ![equation 4+12](http://latex.codecogs.com/gif.latex?F_R%20&plus;%20T_R%20-%20F_B%20%3D%20m_R%20%5Ccdot%20a_R%20%3D%202%20%5Ccdot%20m_R%20%5Ccdot%20a_O)
  * Solutions
    * ![solution 1-1](http://latex.codecogs.com/gif.latex?a_O%20%3D%20%5Cfrac%7B%5Cleft%28%20%5Cmu_O%20%5Ccdot%20m_O%20&plus;%20%5Cmu_R%20%5Ccdot%20m_R%20-%20%5Cmu_L%20%5Ccdot%20m_L%20%5Cright%29%20%5Ccdot%20g%20-%20F_B%7D%7Bm_O%20&plus;%202%20%5Ccdot%20m_R%7D)
    * ![solution 1-2](http://latex.codecogs.com/gif.latex?%5Calpha_O%20%3D%20%5Cfrac%7Br_O%7D%7B%5Cleft%28%20m_O%20&plus;%202%20%5Ccdot%20m_R%20%5Cright%29%20%5Ccdot%20I_O%7D%20%5Cleft%5B%20g%20%5Ccdot%20%28%202%20%5Ccdot%20%5Cmu_O%20%5Ccdot%20m_O%20%5Ccdot%20m_R%20-%20%5Cmu_R%20%5Ccdot%20m_O%20%5Ccdot%20m_R%20-%20%5Cmu_L%20%5Ccdot%20m_O%20%5Ccdot%20m_L%20-%204%20%5Ccdot%20%5Cmu_L%20%5Ccdot%20m_R%20%5Ccdot%20m_L%20%29%20&plus;%20m_O%20%5Ccdot%20F_B%20%5Cright%5D)
    * ![solution 1-3](http://latex.codecogs.com/gif.latex?T_L%20%3D%20%5Cmu_L%20%5Ccdot%20m_L%20%5Ccdot%20g)
    * ![solution 1-4](http://latex.codecogs.com/gif.latex?T_R%20%3D%20%5Cfrac%7Bm_R%20%5Ccdot%20g%20%5Ccdot%20%5Cleft%28%202%20%5Ccdot%20%5Cmu_O%20%5Ccdot%20m_O%20-%20%5Cmu_R%20%5Ccdot%20m_O%20-%202%20%5Ccdot%20%5Cmu_L%20%5Ccdot%20m_L%20%5Cright%29%20&plus;%20m_O%20%5Ccdot%20F_B%7D%7Bm_O%20&plus;%202%20%5Ccdot%20m_R%7D)

* Constraint #4
  * assume that perfect rolling is fulfilled between the pulley and the rope
    * (eqn 13) ![equation 13](http://latex.codecogs.com/gif.latex?l_%7Brolling%7D%20%3D%20r_O%20%5Ccdot%20%5Ctheta_O%20%5CLongrightarrow%20a_%7Brolling%7D%20%3D%20r_O%20%5Ccdot%20%5Calpha_O)

* The solution of problem #1 + constraint #2 + constraint #4
  * Substitute eqn 13 for eqn 9
    * ![equation 14-0](http://latex.codecogs.com/gif.latex?a_%7BL/O%7D%20%3D%20-a_%7BR/O%7D%20%3D%20a_%7Brolling%7D)
    * (eqn 14) ![equation 14](http://latex.codecogs.com/gif.latex?a_%7BL/O%7D%20%3D%20a_L%20-%20a_O%20%3D%20a_%7Brolling%7D)
    * (eqn 15) ![equation 15](http://latex.codecogs.com/gif.latex?a_%7BR/O%7D%20%3D%20a_R%20-%20a_O%20%3D%20-a_%7Brolling%7D)
    * #unknowns = 6 & #equations = 6

  * Systems of linear equations
    * (eqn 1) ![equation 1](http://latex.codecogs.com/gif.latex?F_D%20-%20T_L%20-%20T_R%20%3D%20m_O%20%5Ccdot%20a_O)
    * (eqn 2) ![equation 2](http://latex.codecogs.com/gif.latex?r_O%20%5Ccdot%20T_L%20-%20r_O%20%5Ccdot%20T_R%20%3D%20I_O%20%5Ccdot%20%5Calpha_O)
    * (eqn 3 + 13 + 14) ![equation 3+13+14](http://latex.codecogs.com/gif.latex?T_L%20-%20F_L%20%3D%20m_L%20%5Ccdot%20a_L%20%3D%20m_L%20%5Ccdot%20%5Cleft%28%20a_O%20&plus;%20r_O%20%5Ccdot%20%5Calpha_O%20%5Cright%29)
    * (eqn 4 + 13 + 15) ![equation 4+13+15](http://latex.codecogs.com/gif.latex?F_R%20&plus;%20T_R%20-%20F_B%20%3D%20m_R%20%5Ccdot%20a_R%20%3D%20m_R%20%5Ccdot%20%5Cleft%28%20a_O%20-%20r_O%20%5Ccdot%20%5Calpha_O%20%5Cright%29)

  * Solutions
    * ![solution 2-1](http://latex.codecogs.com/gif.latex?a_O%20%3D)
    * ![solution 2-2](http://latex.codecogs.com/gif.latex?%5Calpha_O%20%3D)
    * ![solution 2-3](http://latex.codecogs.com/gif.latex?T_L%20%3D)
    * ![solution 2-4](http://latex.codecogs.com/gif.latex?T_R%20%3D)

-----

##### Mathematical Formulation
* Equations of Motion of the Object
  * ![equation](http://latex.codecogs.com/gif.latex?m_O%20%5Cddot%20x_O%20%3D%20T_R%20%5Ccos%20%5Ctheta_R%20-%20T_L%20%5Ccos%20%5Ctheta_L%20-%20F_D%20%5Ccos%20%5Ctheta_D)
  * ![equation](http://latex.codecogs.com/gif.latex?_O%20%5Cddot%20y_O%20%3D%20-T_R%20%5Csin%20%5Ctheta_R%20-%20T_L%20%5Csin%20%5Ctheta_L%20&plus;%20F_D%20%5Csin%20%5Ctheta_D)
  * ![equation](http://latex.codecogs.com/gif.latex?I_O%20%5Cddot%20%5Ctheta_O%20%3D%20r_O%20T_L%20-%20r_O%20T_R)
  * ![equation](http://latex.codecogs.com/gif.latex?T_R%20-%20%5Cmu%20%5Ccdot%20M_R%20%5Ccdot%20g%20%3D%20M_R%20%5Ccdot%20a)
  * ![equation](http://latex.codecogs.com/gif.latex?T_L%20%3D%20%5Cmu%20%5Ccdot%20M_L%20%5Ccdot%20g)
  * ![equation](http://latex.codecogs.com/gif.latex?T_R%20-%20T_L%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20%5Ccdot%20M_o%20%5Ccdot%20a)

*  Equations of ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_L) and ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_R)
  * If ![equation](http://latex.codecogs.com/gif.latex?y_L%20%3C%20y_O)
    * ![equation](http://latex.codecogs.com/gif.latex?l_L%20%3D%20%5Csqrt%20%7B%28x_L%20-%20x_O%29%5E2%20&plus;%20%28y_L%20-%20y_O%29%5E2%7D)
    * ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_L%20%3D%20%5Cpi%20-%20%5Ccos%5E%7B-1%7D%28%5Cfrac%7Bl_L%7D%7Br_O%7D%29%20-%20%5Ccos%5E%7B-1%7D%28%5Cfrac%7Bl_L%7D%7By_O-y_L%7D%29)
  * If ![equation](http://latex.codecogs.com/gif.latex?y_R%20%3C%20y_O)
    * ![equation](http://latex.codecogs.com/gif.latex?l_R%20%3D%20%5Csqrt%20%7B%28x_R%20-%20x_O%29%5E2%20&plus;%20%28y_R%20-%20y_O%29%5E2%7D)
    * ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_R%20%3D%20%5Cpi%20-%20%5Ccos%5E%7B-1%7D%28%5Cfrac%7Bl_R%7D%7Br_O%7D%29%20-%20%5Ccos%5E%7B-1%7D%28%5Cfrac%7Bl_R%7D%7By_O-y_R%7D%29)

* Equations of Motion of the Boat
  * ![equation](http://latex.codecogs.com/gif.latex?m_B%20%5Cddot%20x_B%20%3D%20F_B%20%5Ccos%20%5Ctheta_B%20-%20T_R%20%5Ccos%20%5Ctheta_R)
  * ![equation](http://latex.codecogs.com/gif.latex?m_B%20%5Cddot%20y_B%20%3D%20-F_B%20%5Csin%20%5Ctheta_B%20-%20T_R%20%5Csin%20%5Ctheta_R)

* Runge-Kutta method to verify

  [[ dragging code ]]

-----

##### General Case (derived by Sang-Wook Lee)

* Figure 5

![Figure 5](https://github.com/sangwook236/general-development-and-testing/wiki/images/Tethered_Robot_fig5.png)

* Problem #2
  * +x axis denotes the motion direction of each object 
  * For the pulley(object)
    * (eqn 16) ![equation 16](http://latex.codecogs.com/gif.latex?-F_D%20&plus;%20T_L%20%5Ccos%20%5Cleft%28%20%5Ctheta_D%20-%20%5Ctheta_L%20%5Cright%29%20&plus;%20T_R%20%5Ccos%20%5Cleft%28%20%5Cpi%20-%20%5Ctheta_D%20-%20%5Ctheta_R%20%5Cright%29%20%3D%20m_O%20%5Ccdot%20a_O%5E%7B%5Cparallel%7D)
    * (eqn 17) ![equation 17](http://latex.codecogs.com/gif.latex?-T_L%20%5Csin%20%5Cleft%28%20%5Ctheta_D%20-%20%5Ctheta_L%20%5Cright%29%20&plus;%20T_R%20%5Csin%20%5Cleft%28%20%5Cpi%20-%20%5Ctheta_D%20-%20%5Ctheta_R%20%5Cright%29%20%3D%20m_O%20%5Ccdot%20a_O%5E%7B%5Cperp%7D%20%3D%200%20%28%3F%29)
    * (eqn 18) ![equation 18](http://latex.codecogs.com/gif.latex?r_O%20%5Ccdot%20T_L%20-%20r_O%20%5Ccdot%20T_R%20%3D%20I_O%20%5Ccdot%20%5Calpha_O)
  * At the left end of the rope
    * (eqn 19) ![equation 19](http://latex.codecogs.com/gif.latex?T_L%20-%20F_L%20%3D%20m_L%20%5Ccdot%20a_L)
  * At the right end of the rope
    * (eqn 20) ![equation 20](http://latex.codecogs.com/gif.latex?F_B%20%5Ccos%20%5Cleft%28%20%5Ctheta_B%20-%20%5Ctheta_V%20%5Cright%29%20-%20T_R%20%5Ccos%20%5Cleft%28%20%5Ctheta_V%20-%20%5Ctheta_R%20%5Cright%29%20-%20F_R%20%3D%20m_R%20%5Ccdot%20a_R)
    * (eqn 21) ![equation 21](http://latex.codecogs.com/gif.latex?F_B%20%5Csin%20%5Cleft%28%20%5Ctheta_B%20-%20%5Ctheta_V%20%5Cright%29%20-%20T_R%20%5Csin%20%5Cleft%28%20%5Ctheta_V%20-%20%5Ctheta_R%20%5Cright%29%20%3D%20m_R%20%5Ccdot%20a%5E%7B%5Cperp%7D_R%20%3D%200%20%5CLongrightarrow%20F_B%20%5Csin%20%5Cleft%28%20%5Ctheta_B%20-%20%5Ctheta_V%20%5Cright%29%20%3D%20T_R%20%5Csin%20%5Cleft%28%20%5Ctheta_V%20-%20%5Ctheta_R%20%5Cright%29)
  * Compute ![equation](http://latex.codecogs.com/gif.latex?x_A%2C%20y_A%2C%20x_B%2C%20y_B) from equations of tangent lines to a circle
    * (eqn 22) ![equation 22](http://latex.codecogs.com/gif.latex?x_A%20%3D%20x_A%20%5Cleft%28%20x_L%2C%20y_L%2C%20x_O%2C%20y_O%2C%20r_O%20%5Cright%29)
    * (eqn 23) ![equation 23](http://latex.codecogs.com/gif.latex?y_A%20%3D%20y_A%20%5Cleft%28%20x_L%2C%20y_L%2C%20x_O%2C%20y_O%2C%20r_O%20%5Cright%29)
    * (eqn 24) ![equation 24](http://latex.codecogs.com/gif.latex?x_B%20%3D%20x_B%20%5Cleft%28%20x_R%2C%20y_R%2C%20x_O%2C%20y_O%2C%20r_O%20%5Cright%29)
    * (eqn 25) ![equation 25](http://latex.codecogs.com/gif.latex?y_B%20%3D%20y_B%20%5Cleft%28%20x_R%2C%20y_R%2C%20x_O%2C%20y_O%2C%20r_O%20%5Cright%29)
  * Compute ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_L%2C%20%5Ctheta_R)
    * (eqn 26) ![equation 26](http://latex.codecogs.com/gif.latex?%5Ctheta_L%20%3D%20%5Ctan%5E%7B-1%7D%20%5Cfrac%7Bx_O%20-%20x_A%7D%7By_A%20-%20y_O%7D)
    * (eqn 27) ![equation 27](http://latex.codecogs.com/gif.latex?%5Ctheta_R%20%3D%20%5Ctan%5E%7B-1%7D%20%5Cfrac%7Bx_B%20-%20x_O%7D%7By_B%20-%20y_O%7D)
  * For the length of rope
    * (eqn 28) ![equation 28](http://latex.codecogs.com/gif.latex?l%20%3D%20l_L%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Ctheta_L%20&plus;%20%5Ctheta_R%20%5Cright%29%20&plus;%20l_R %3D%20%5Csqrt%7B%7B%5Cleft%28%20x_L%20-%20x_A%20%5Cright%29%7D%5E2%20&plus;%20%7B%5Cleft%28%20y_L%20-%20y_A%20%5Cright%29%7D%5E2%7D%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Ctheta_L%20&plus;%20%5Ctheta_R%20%5Cright%29%20&plus;%20%5Csqrt%7B%7B%5Cleft%28%20x_R%20-%20x_B%20%5Cright%29%7D%5E2%20&plus;%20%7B%5Cleft%28%20y_R%20-%20y_B%20%5Cright%29%7D%5E2%7D)

  * Knowns
    * (eqn 5) ![equation 5](http://latex.codecogs.com/gif.latex?F_D%20%3D%20%5Cmu_O%20%5Ccdot%20m_O%20%5Ccdot%20g)
    * (eqn 6) ![equation 6](http://latex.codecogs.com/gif.latex?F_L%20%3D%20%5Cmu_L%20%5Ccdot%20m_L%20%5Ccdot%20g)
    * (eqn 7) ![equation 7](http://latex.codecogs.com/gif.latex?F_R%20%3D%20%5Cmu_R%20%5Ccdot%20m_R%20%5Ccdot%20g)
  * Givens
    * ![given](http://latex.codecogs.com/gif.latex?F_B%2C%20%5Ctheta_B)

  * The number of unknowns = 9 &rarr; ![unknown](http://latex.codecogs.com/gif.latex?x_O%2C%20y_O%2C%20%5Ctheta_O%2C%20x_L%2C%20y_L%2C%20x_R%2C%20y_R%2C%20T_L%2C%20T_R)
  * The number of equations = 6 (eqns 16 ~ 21) + 1 (eqn 28)

* Applicable constraints
  * If the left end of the rope is fixed
    * ![equation](http://latex.codecogs.com/gif.latex?%5Cdot%20x_L%20%3D%20%5Cdot%20y_L%20%3D%20%5Cddot%20x_L%20%3D%20%5Cddot%20y_L%20%3D%200)
  * If the object(pulley) moves in constant direction
    * ![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cdot%20y_O%7D%7B%5Cdot%20x_O%7D%20%3D%20%5Cfrac%7B%5Cddot%20y_O%7D%7B%5Cddot%20x_O%7D%20%3D%20const)
  * If the right end of the rope moves in constant direction
    * ![equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cdot%20y_R%7D%7B%5Cdot%20x_R%7D%20%3D%20%5Cfrac%7B%5Cddot%20y_R%7D%7B%5Cddot%20x_R%7D%20%3D%20const)

* Constraint #5
  * Assume that the rope is inextensible
    * (eqn 29) ![equation 29](http://latex.codecogs.com/gif.latex?l_L%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Ctheta_L%20&plus;%20%5Ctheta_R%20%5Cright%29%20&plus;%20l_R%20%3D%20l%20%5CLongrightarrow%20%5Cdot%20l_L%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Cdot%20%5Ctheta_L%20&plus;%20%5Cdot%20%5Ctheta_R%20%5Cright%29%20&plus;%20%5Cdot%20l_R%20%3D%200)
      * ![equation 29-1](http://latex.codecogs.com/gif.latex?%5CLongrightarrow%20%5Cddot%20l_L%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Cddot%20%5Ctheta_L%20&plus;%20%5Cddot%20%5Ctheta_R%20%5Cright%29%20&plus;%20%5Cddot%20l_R%20%3D%200%20%5CLongrightarrow%20a_%7BL/O%7D%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Cddot%20%5Ctheta_L%20&plus;%20%5Cddot%20%5Ctheta_R%20%5Cright%29%20&plus;%20a_%7BR/O%7D%20%3D%200)
      * ![equation 29-2](http://latex.codecogs.com/gif.latex?%7B%5Cvec%7Ba%7D%7D_%7BL/O%7D%20%3D%20a_%7BL/O%7D%5E%7B%5Cparallel%7D%20%5Cvec%7Bu%7D%20&plus;%20a_%7BL/O%7D%5E%7B%5Cperp%7D%20%5Cvec%7Bv%7D%20%3D%20a_%7BL/O%7D%5E%7B%5Cparallel%7D%20%5Cvec%7Bu%7D%2C%20a_%7BL/O%7D%20%3D%20a_%7BL/O%7D%5E%7B%5Cparallel%7D)
      * ![equation 29-3](http://latex.codecogs.com/gif.latex?%7B%5Cvec%7Ba%7D%7D_%7BL/O%7D%20%3D%20a_%7BL/O%7D%5E%7B%5Cparallel%7D%20%5Cvec%7Bu%7D%20&plus;%20a_%7BL/O%7D%5E%7B%5Cperp%7D%20%5Cvec%7Bv%7D%20%3D%20a_%7BL/O%7D%5E%7B%5Cparallel%7D%20%5Cvec%7Bu%7D%2C%20a_%7BL/O%7D%20%3D%20a_%7BL/O%7D%5E%7B%5Cparallel%7D)

* the solution of problem #2 + constraint #1 + constraint #5
  * (eqn 30) ![equation 30](http://latex.codecogs.com/gif.latex?T_L%20%3D%20F_L) from eqn 8 (![equation 8](http://latex.codecogs.com/gif.latex?a_L%20%3D%200)) & 19
    * The number of unknowns = ?
    * The number of equations = ?

  * (eqn 31) ![equation 31](http://latex.codecogs.com/gif.latex?a_%7BL/O%7D%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Cddot%20%5Ctheta_L%20&plus;%20%5Cddot%20%5Ctheta_R%20%5Cright%29%20&plus;%20a_%7BR/O%7D%20%3D%200%20%5CLongrightarrow%20%28a_L%20-%20a_O%29%20&plus;%20r_O%20%5Ccdot%20%5Cleft%28%20%5Cddot%20%5Ctheta_L%20&plus;%20%5Cddot%20%5Ctheta_R%20%5Cright%29%20&plus;%20%28a_R%20-%20a_O%29%20%3D%200%20%5CLongrightarrow%20a_R%20%3D%202%20%5Ccdot%20a_O%20-%20r_O%20%5Ccdot%20%5Cleft%28%20%5Cddot%20%5Ctheta_L%20&plus;%20%5Cddot%20%5Ctheta_R%20%5Cright%29) from eqn 8 & 29
    * The number of unknowns = ?
    * The number of equations = ?

  * Systems of linear equations
    * (eqn ?) 
    * (eqn ?) 
    * (eqn ?) 
    * (eqn ?) 
    * (eqn ?) 
    * (eqn ?) 

  * Solutions
    * ![solution 3-1](http://latex.codecogs.com/gif.latex?a_O%20%3D)
    * ![solution 3-2](http://latex.codecogs.com/gif.latex?%5Calpha_O%20%3D)
    * ![solution 3-3](http://latex.codecogs.com/gif.latex?T_L%20%3D)
    * ![solution 3-4](http://latex.codecogs.com/gif.latex?T_R%20%3D)
    * ![solution 3-5](http://latex.codecogs.com/gif.latex?%5Ctheta_L%20%3D)
    * ![solution 3-6](http://latex.codecogs.com/gif.latex?%5Ctheta_R%20%3D)

* the solution of problem #2 + constraint #4 + constraint #5
    * The number of unknowns = ?
    * The number of equations = ?

  * Systems of linear equations
    * (eqn ?)
    * (eqn ?)
    * (eqn ?)
    * (eqn ?)
    * (eqn ?)
    * (eqn ?)

  * Solutions
    * ![solution 4-1](http://latex.codecogs.com/gif.latex?a_O%20%3D)
    * ![solution 4-2](http://latex.codecogs.com/gif.latex?%5Calpha_O%20%3D)
    * ![solution 4-3](http://latex.codecogs.com/gif.latex?T_L%20%3D)
    * ![solution 4-4](http://latex.codecogs.com/gif.latex?T_R%20%3D)
    * ![solution 4-5](http://latex.codecogs.com/gif.latex?%5Ctheta_L%20%3D)
    * ![solution 4-6](http://latex.codecogs.com/gif.latex?%5Ctheta_R%20%3D)

## Striking by Tethered Robot

##### Problem Statement [Part-1]
* Figure 2

![Figure 2](https://github.com/sangwook236/general-development-and-testing/wiki/images/Tethered_Robot_fig2.png)

* Assumption
  * This is an uniform circular motion: the robot traverse at constant speed.

-----

##### Mathematical Formulation
Given initial ![equation](http://latex.codecogs.com/gif.latex?x_%7Bci%7D) and ![equation](http://latex.codecogs.com/gif.latex?%5Cdot%20x_%7Bci%7D) where ![equation](http://latex.codecogs.com/gif.latex?i%3D%5B1%2Cn%5D)
* Equations of Motion of the tail
  * for each chain ![equation](http://latex.codecogs.com/gif.latex?i%20%3D%20%5B1%2Cn%5D)
  * ![equation](http://latex.codecogs.com/gif.latex?M_%7Bc1%7D%5Cddot%20x_%7Bc1%7D%20%3D%20M_r%5Ccdot%20%5Cfrac%7BV%5E2%7D%7BR%7D%20cos%28%5Ctheta_r%29%20-%20%5Cmu%20%5Ccdot%20%5Csum%5En_1%20M_%7Bcn%7D%20g)
  * ![equation](http://latex.codecogs.com/gif.latex?M_%7Bc1%7D%5Cddot%20y_%7Bc1%7D%20%3D%20M_r%5Ccdot%20%5Cfrac%7BV%5E2%7D%7BR%7D%20sin%28%5Ctheta_r%29%20-%20%5Cmu%20%5Ccdot%20%5Csum%5En_1%20M_%7Bcn%7D%20g)
  * ![equation](http://latex.codecogs.com/gif.latex?M_%7Bc2%7D%5Cddot%20x_%7Bc2%7D%20%3D%20M_%7Bc1%7D%5Cddot%20x_%7Bc1%7D%20-%20%5Cmu%20%5Ccdot%20%5Csum%5En_2%20M_%7Bcn%7D%20g)
  * ![equation](http://latex.codecogs.com/gif.latex?M_%7Bc2%7D%5Cddot%20y_%7Bc2%7D%20%3D%20M_%7Bc1%7D%5Cddot%20y_%7Bc1%7D%20-%20%5Cmu%20%5Ccdot%20%5Csum%5En_2%20M_%7Bcn%7D%20g)

    ....

  * ![equation](http://latex.codecogs.com/gif.latex?M_%7Bc%28i&plus;1%29%7D%5Cddot%20x_%7Bc2%7D%20%3D%20M_%7Bci%7D%5Cddot%20x_%7Bci%7D%20-%20%5Cmu%20%5Ccdot%20%5Csum%5En_%7Bi&plus;1%7D%20M_%7Bcn%7D%20g)
  * ![equation](http://latex.codecogs.com/gif.latex?M_%7Bc%28i&plus;1%29%7D%5Cddot%20y_%7Bc2%7D%20%3D%20M_%7Bci%7D%5Cddot%20y_%7Bci%7D%20-%20%5Cmu%20%5Ccdot%20%5Csum%5En_%7Bi&plus;1%7D%20M_%7Bcn%7Dg)
*  Equations of ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_r)
  * ![equation](http://latex.codecogs.com/gif.latex?%5Ctheta_r%20%3D%20%5Ctheta_%7Binitial%7D&plus;%20%5Comega%20%5Ccdot%20t%20%3D%20%5Cfrac%7BV%7D%7BR%7D%20%5Ccdot%20t)