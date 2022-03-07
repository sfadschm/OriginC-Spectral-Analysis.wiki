 . .   r o l e : :   u n d e r l i n e 
         : c l a s s :   u n d e r l i n e 
 
 . .   c s s c l a s s : :   t i t l e 
 
       | | | | 
 
 * * L a s t   U p d a t e : * *   0 7 . 0 3 . 2 0 2 2   ( v 1 . 2 . 2 ) 
 
 T h i s   i s   a n   * O r i g i n C *   l i b r a r y   p r o v i d i n g   s e v e r a l   s c r i p t s   f o r   i m p o r t i n g , 
 h a n d l i n g ,   a n d   e v a l u a t i n g   s p e c t r o s c o p i c   d a t a .   N o   w a r r a n t y   i s   g i v e n   f o r 
 f u n c t i o n a l i t y   o r   c o r r e c t n e s s ,   p l e a s e   v e r i f y   a l l   r e s u l t s   g e n e r a t e d   w i t h 
 t h i s   s c r i p t   m a n u a l l y . 
 
 A l l   m e t h o d s   h a v e   b e e n   t e s t e d   w i t h   * O r i g i n P r o   2 0 2 1 - 2 0 2 1 b * ;   o l d e r   p r o g r a m 
 v e r s i o n s   s h o u l d   b e   u p d a t e d   a n y w a y s . 
 
 . .   c o n t e n t s : : 
       : d e p t h :   3 
 
 . .   r a w : :   p d f 
 
         P a g e B r e a k   d o c s P a g e 
 
 I n s t a l l a t i o n 
 = = = = = = = = = = = = 
 
 1 .   C o p y   t h e   f i l e   : l i t e r a l : ` \     b u i l d / S p e c t r a l   A n a l y s i s . o p x   \   `   t o   a   l o c a t i o n   o n   y o u r 
       c o m p u t e r . 
 
 2 .   R u n   * O r i g i n P r o * . 
 
 3 .   D r a g   a n d   d r o p   : l i t e r a l : ` \     S p e c t r a l   A n a l y s i s . o p x   \   `   i n t o   * O r i g i n P r o * .   T h e 
       i n s t a l l a t i o n   p r o c e s s   w i l l   s t a r t   a u t o m a t i c a l l y   a n d   a d d   a l l   r e q u i r e d 
       f i l e s   t o   t h e   * U s e r   F o l d e r   W o r k s p a c e * . 
 
       I f   a n y   e r r o r s   o c c u r ,   t h e   s c r i p t   w i l l   s h o w   a   p r o m p t .   P l e a s e   c o n t a c t 
       t h e   s c r i p t   p r o v i d e r   w i t h   t h e   d i s p l a y e d   e r r o r   c o d e . 
 
 4 .   A l l   s c r i p t s   w i l l   n o w   b e   a v a i l a b l e   a f t e r   e a c h   s t a r t   o f   * O r i g i n P r o * . 
 
 U s a g e 
 = = = = = 
 
 1 .   O p e n   t h e   * S c r i p t   W i n d o w * . 
 
       ( * W i n d o w *   /   * S c r i p t   W i n d o w *   o r   S h o r t c u t   * A l t   +   S h i f t   +   3 * ) 
 
 2 .   T y p e   t h e   n a m e   o f   a   s c r i p t   ( s e e   ` M e t h o d s   < # m e t h o d s > ` _ )   i n t o   t h e   w i n d o w   a n d   c o n f i r m   w i t h   * E n t e r * . 
 
       ( E a c h   * E n t e r *   i n s i d e   t h e   * S c r i p t   W i n d o w *   w i l l   b e   i n t e r p r e t e d   a s   a 
       c o m m a n d   c a l l .   I f   t h e   c u r r e n t   r o w   d o e s   n o t   c o n t a i n   a   v a l i d   s c r i p t 
       n a m e ,   a n   e r r o r   w i l l   b e   p r i n t e d . ) 
 
 E x t e n d i n g 
 = = = = = = = = = 
 
 T h i s   p a c k a g e   c a n   e a s i l y   b e   e x t e n d e d   b y   o t h e r   c o d e   m o d u l e s . 
 
 S e e   t h e   ` D e v e l o p e r   G u i d e   < D e v e l o p e r - G u i d e > ` _   a n d   t h e 
 * E x a m p l e   P l u g i n *   c o d e   i n   t h e   * s r c *   d i r e c t o r y . 
 
 D e b u g g i n g 
 = = = = = = = = = 
 
 I f   y o u   n e e d   t o   d e b u g   t h e   r u n t i m e   o f   a n y   f u n c t i o n   f r o m   t h i s   l i b r a r y   o r 
 y o u r   o w n ,   y o u   c a n   u s e   t h e   : l i t e r a l : ` \     t i m e r ( s t r i n g   l a b e l )   \   `   m e t h o d . 
 
 1 .   S k i p p i n g   t h e   * l a b e l *   p a r a m e t e r   r e s e t s   t h e   t i m e r   w i t h o u t   o u t p u t : : 
 
               t i m e r ( ) ; 
               / /   n o   o u t p u t 
 
 2 .   T o   g e n e r a t e   o u t p u t ,   p a s s   a   d e s c r i p t o r   t o   t h e   * l a b e l *   p a r a m e t e r : : 
 
               t i m e r ( " T r a n s p o s e   S h e e t " ) ; 
               / /   o u t p u t :   " T r a n s p o s e   S h e e t :   1 9   m s " 
 
 M e t h o d s 
 = = = = = = = = = 
 
 A l l   c a l l a b l e   m e t h o d s   c a n   b e   l o o k e d   u p   i n   t h e   f i l e   : l i t e r a l : ` \     m a i n . c   \   `   a n d   d o   n o t 
 r e q u i r e   a n y   p a r a m e t e r s   t o   b e   p a s s e d   w h e n   c a l l i n g   t h e m . 
 
 H e l p e r   m e t h o d s   a r e   i n   t h e   h e a d e r   f i l e s   ( : l i t e r a l : ` \     * . h   \   ` )   i n   t h e   c o r r e s p o n d i n g 
 s u b f o l d e r s .   T h e y   c a n   i n   p r i n c i p l e   a l s o   b e   c a l l e d   f r o m   t h e   * S c r i p t   W i n d o w * , 
 h o w e v e r ,   i n   t h i s   c a s e   t h e   f u n c t i o n   p a r a m e t e r s   m u s t   b e   p a s s e d   i m m e d i a t e l y . 
 
 D a t a   H a n d l i n g 
 - - - - - - - - - - - - - 
 
 i m p o r t 
 ^ ^ ^ ^ ^ ^ 
 
 A u t o m a t e s   d a t a   i m p o r t   f r o m   a   v a r i e t y   o f   s o u r c e s .   T h e   i m p o r t   f u n c t i o n s 
 f o r   s p e c t r a ,   3 D - m a p s   a n d   X Y - | l a m b d a | - I   d a t a   s u p p o r t   p u s h i n g   h e a d e r   l i n e s   t o   t h e 
 O r i g i n P r o   w o r k s h e e t   u s e r   p a r a m e t e r s   w i t h   t h e   p s e u d o - s y n t a x 
 * P a r a m N a m e : { T A B } V a l u e * . 
 
 : u n d e r l i n e : ` P a r a m e t e r s ` 
 " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   3 0   7 0 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     T a r g e t   W o r k b o o k   \   ` 
               -   N a m e   o f   t h e   w o r k b o o k   t o   a p p e n d   t h e   i m p o r t e d   d a t a   t o . 
                   I f   n o t   s e t ,   w i l l   c r e a t e   a   n e w   w o r k b o o k . 
 
           *   -   : l i t e r a l : ` \     T a r g e t   W o r k s h e e t   \   ` 
               -   N a m e   o f   t h e   w o r k s h e e t   t o   a p p e n d   t h e   i m p o r t e d   d a t a 
                   t o .   I f   n o t   s e t ,   w i l l   c r e a t e   a   n e w   w o r k s h e e t . 
 
           *   -   : l i t e r a l : ` \     D a t a   T y p e   \   ` 
               -   T h e   s o u r c e   t y p e   o f   t h e   d a t a   ( s e e   * b * ) . 
 
           *   -   : l i t e r a l : ` \     D e l i m i t e r   \   ` 
               -   T h e   c o l u m n   v a l u e   d e l i m i t e r   o f   t h e   s o u r c e   f i l e   ( u s u a l l y 
                   * T a b * ,   s o m e t i m e s   * W h i t e s p a c e * ) . 
 
           *   -   : l i t e r a l : ` \     D e c .   S e p a r a t o r   \   ` 
               -   T h e   d e c i m a l   s e p a r a t o r   o f   t h e   s o u r c e   f i l e . 
 
           *   -   : l i t e r a l : ` \     C o n s t a n t   X - A x e s   \   ` 
               -   I f   c h e c k e d ,   r e m o v e s   t h e   * X * - c o l u m n s   o f   a l l   i m p o r t e d 
                   f i l e s   e x c e p t   t h e   f i r s t . 
 
           *   -   : l i t e r a l : ` \     C r e a t e   S p a r k l i n e s ?   \   ` 
               -   I f   c h e c k e d ,   c r e a t e s   s p a r k l i n e s   f o r   a l l   i m p o r t e d 
                   d a t a   c o l u m n s .   ( U s e   w i t h   c a u t i o n ,   c r e a t e s   h e a v y   C P U   l o a d ! ) 
 
 : u n d e r l i n e : ` D a t a t y p e s ` 
 " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 5   7 5 
           : h e a d e r - r o w s :   1 
 
           *   -   * * D a t a   T y p e * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     S p e c t r a   F i l e s   \   ` 
               -   E . g . ,   s p e c t r a   f r o m   * L a b S p e c *   o r   * U V P r o b e * .   I m p o r t e d 
                   f i l e   n a m e s   w i l l   b e   w r i t t e n   t o   t h e   c o l u m n   c o m m e n t s . 
 
           *   -   : l i t e r a l : ` \     3 D - M a p s   \   ` 
               -   E . g . ,   t i m e   t r a c e s   f r o m   * L a b S p e c * ,   p e a k   m a p s   f r o m   * N T - M D T *   o r 
                   R a m a n   i m a g e s   g e n e r a t e d   w i t h   t h e   * R a m a n   T o o l   S e t   2 . 0 * .   T h e   f i l e   s t r u c t u r e 
                   m u s t   b e   * X Y - I *   . . .   F i l e   n a m e s   a r e   u s e d   a s   w o r k s h e e t   n a m e s . 
                   * X Y * - c o o r d i n a t e s   a n d   o t h e r   a x e s   a r e   w r i t t e n   t o   t h e   u s e r   p a r a m e t e r s . 
 
           *   -   : l i t e r a l : ` \     4 D - M a p s   \   ` 
               -   E . g . ,   r a w   m a p   d a t a   f r o m   * N T - M D T *   ( X Y - | l a m b d a | - I   . . . ) .   F i l e   n a m e s 
                   a r e   u s e d   a s   w o r k s h e e t   n a m e s .   * X Y * - c o o r d i n a t e s   a r e   w r i t t e n   t o   t h e   u s e r 
                   p a r a m e t e r s .   N o t e   t h a t   * N T - M D T *   d a t a   m u s t   b e   e x p o r t e d   f r o m   * I m a g e 
                   A n a l y s i s *   a s   a   * M A T L A B *   f i l e   ( * \ * . m * ) ! 
 
           *   -   : l i t e r a l : ` \     T r a c k s   \   ` 
               -   X M L - F i l e s   g e n e r a t e d   v i a   * I m a g e J   T r a c k M a t e *   c o n t a i n i n g   p a r t i c l e 
                   t r a c k i n g   i n f o r m a t i o n .   M e t a d a t a   ( e . g . ,   * t i m e   a x i s *   a n d   * X Y * - c o o r d i n a t e s ) 
                   a r e   w r i t t e n   t o   t h e   u s e r   p a r a m e t e r s . 
 
 c o r r e c t 
 ^ ^ ^ ^ ^ ^ ^ 
 
 M a n i p u l a t e s   a l l   d a t a s e t s   i n   a   s e l e c t a b l e   w o r k s h e e t   o f   t h e   a c t i v e 
 w o r k b o o k .   F o r   e a c h   s e l e c t e d   m e t h o d ,   t h e   r e s u l t s   a r e   s t o r e d   i n   a   n e w 
 w o r k s h e e t ,   w h i c h   i s   t h e n   u s e d   a s   t h e   d a t a   s o u r c e   w o r k s h e e t   f o r   t h e 
 s u b s e q u e n t   c o r r e c t i o n   m e t h o d . 
 
 : u n d e r l i n e : ` P a r a m e t e r s `   ( v a r y   d e p e n d i n g   o n   t h e   c h o s e n   m e t h o d ) 
 " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 0   8 0 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     D a t a   S o u r c e   \   ` 
               -   D r o p d o w n   f i e l d   t o   s e l e c t   t h e   s o u r c e   d a t a   w o r k s h e e t . 
 
           *   -   : l i t e r a l : ` \     W o r k s h e e t   \   ` 
               -   D r o p d o w n   f i e l d   t o   s e l e c t   t h e   r e f e r e n c e   d a t a   w o r k s h e e t   ( o n l y 
                   i n   s e l e c t e d   m e t h o d s ) . 
 
           *   -   : l i t e r a l : ` \     P a r a m e t e r   \   ` 
               -   D r o p d o w n   f i e l d   t o   s e l e c t   t h e   u s e r   p a r a m e t e r   c o n t a i n i n g   t h e 
                   r e f e r e n c e   d a t a   ( i n   t h e   c u r r e n t   w o r k s h e e t )   o r   c o n n e c t i n g   t h e   d a t a   a n d 
                   r e f e r e n c e   w o r k s h e e t s   ( o n l y   i n   s e l e c t e d   m e t h o d s ) . 
 
 : u n d e r l i n e : ` M e t h o d s `   ( s e l e c t e d   v i a   c h e c k b o x e s   i n   i n i t i a l   d i a l o g ) 
 " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   3 7   6 3 
           : h e a d e r - r o w s :   1 
 
           *   -   * * M e t h o d * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     M a s k e d   D a t a   R e m o v a l   \   ` 
               -   C l e a r s   a l l   c e l l s   o f   t h e   s o u r c e   w o r k s h e e t   t h a t   h a v e 
                   b e e n   * m a s k e d *   ( e . g . ,   i n   a   g r a p h   w i n d o w )   a n d   f i l l s   t h e m   w i t h   m e a n   v a l u e s 
                   ( a v e r a g i n g   w i n d o w :   1 0   d a t a   p o i n t s ) . 
 
           *   -   : l i t e r a l : ` \     B a c k g r o u n d   S u b t r a c t i o n   \   ` 
               -   S u b t r a c t s   r e f e r e n c e   d a t a   f r o m   a l l   d a t a s e t s . 
 
                   T h e   * R e f e r e n c e *   m o d e   u s e s   r e f e r e n c e   s p e c t r a   c o n n e c t e d   v i a   a   s e l e c t a b l e 
                   u s e r   p a r a m e t e r . 
 
                   * * P a r a m e t e r s : * *   * W o r k s h e e t * ,   * P a r a m e t e r * 
 
                   T h e   * M e d i a n *   m o d e   u s e s   t h e   m e d i a n   v a l u e   o f   t h e   u s e r   d e f i n e d   s p e c t r a l 
                   s u b r e g i o n . 
 
                   * * P a r a m e t e r s : * *   * S t a r t * ,   * S t o p * 
 
                   T h e   * C o n s t a n t *   m o d e   u s e s   a   f i x e d   v a l u e . 
 
                   * * P a r a m e t e r s : * *   * V a l u e * 
 
           *   -   : l i t e r a l : ` \     S p i k e   R e m o v a l   \   ` 
               -   A u t o m a t i c a l l y   r e m o v e s   s p i k e s   f r o m   t h e   w o r k s h e e t .   T h i s 
                   m e t h o d   i s   b a s e d   o n   t h e   W h i t a k e r - H a y e r   a l g o r i t h m ,   s e e   ` C h e m o l a b 
                   2 0 1 8   < h t t p s : / / d x . d o i . o r g / 1 0 . 1 0 1 6 / j . c h e m o l a b . 2 0 1 8 . 0 6 . 0 0 9 > ` _ _ . 
 
                   * * P a r a m e t e r s : * *   * Z - T h r e s h o l d * ,   * A v e r a g i n g   W i d t h * 
 
           *   -   : l i t e r a l : ` \     S e t u p   C o r r e c t i o n   \   ` 
               -   A p p l i e s   a   s e t u p   c a l i b r a t i o n   c u r v e   t o   t h e   s o u r c e   d a t a 
                   b y   d i v i s i o n .   I f   n o   r e f e r e n c e   u s e r   l a b e l   i s   s e l e c t e d ,   t h i s   m e t h o d 
                   d e f a u l t s   t o   t h e   f i r s t   t w o   c o l u m n s   o f   t h e   r e f e r e n c e   w o r k s h e e t . 
 
                   * * P a r a m e t e r s : * *   * W o r k s h e e t ,   P a r a m e t e r * 
 
           *   -   : l i t e r a l : ` \     F i l t e r   C o r r e c t i o n   \   ` 
               -   C o r r e c t s   t h e   s o u r c e   d a t a   w i t h   a   s e t   o f   n e u t r a l 
                   d e n s i t y   f i l t e r   t r a n s m i s s i o n   c u r v e s   b y   d i v i s i o n .   T h e   t r a n s m i s s i o n   d a t a   o f 
                   t h e   f i l t e r s   m u s t   b e   a b s o l u t e   v a l u e s . 
 
                   * * P a r a m e t e r s : * *   * W o r k s h e e t * ,   * P a r a m e t e r * 
 
           *   -   : l i t e r a l : ` \     I n t e g r a t i o n   C o r r e c t i o n   \   ` 
               -   D i v i d e s   a l l   d a t a s e t s   b y   t h e   i n t e g r a t i o n   t i m e 
                   p r o v i d e d   i n   a   u s e r   p a r a m e t e r   o f   t h e   s o u r c e   w o r k s h e e t .   T h e   s e l e c t e d   u s e r 
                   l a b e l   m u s t   o n l y   c o n t a i n   n u m e r i c a l   d a t a ! 
 
                   * * P a r a m e t e r s : * *   * P a r a m e t e r * 
 
           *   -   : l i t e r a l : ` \     J a c o b i a n   T r a n s f o r m a t i o n   \   ` 
               -   P e r f o r m s   a   J a c o b i a n   T r a n s f o r m a t i o n   t o   t h e 
                   e n e r g y   s p a c e   o n   a l l   s o u r c e   d a t a s e t s   ( C a u t i o n !   N o t   t o   b e   u s e d   f o r   P L E   o r 
                   a b s o r p t i o n   d a t a . ) . 
 
                   * * P a r a m e t e r s * * :   * n o n e * 
 
           *   -   : l i t e r a l : ` \     N o r m a l i s a t i o n   \   ` 
               -   N o r m a l i s e s   a l l   s o u r c e   d a t a s e t s   b y   d i v i d i n g   t h e m   b y 
                   t h e i r   r e s p e c t i v e   m a x i m u m   v a l u e . 
 
                   * * P a r a m e t e r s : * *   * n o n e * 
 
 a n a l y z e 
 ^ ^ ^ ^ ^ ^ ^ 
 
 E x e c u t e s   s i m p l e   s p e c t r o s c o p i c   a n a l y t i c s   o n   t h e   c u r r e n t   w o r k s h e e t . 
 
 : u n d e r l i n e : ` P a r a m e t e r s ` 
 " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 7   7 3 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     D a t a s e t   N a m e   \   ` 
               -   T h e   n a m e   t h a t   w i l l   a p p e a r   i n   t h e   l o n g   n a m e   o f   t h e   r e s u l t 
                   c o l u m n   i n   t h e   e v a l u a t i o n   s h e e t . 
 
           *   -   : l i t e r a l : ` \     M e t h o d   \   ` 
               -   T h e   m a t h e m a t i c a l   e v a l u a t i o n   m e t h o d   t o   a p p l y   t o   t h e   d a t a . 
 
           *   -   : l i t e r a l : ` \     S k i p   A b s c i s s a e ?   \   ` 
               -   I f   c h e c k e d ,   d o e s   n o t   g e n e r a t e   n e w   a b s c i s s a   i n   t h e 
                   r e s u l t   s h e e t ,   e . g . ,   i f   t h e y   h a v e   a l r e a d y   b e e n   g e n e r a t e d   w i t h   t h e   l a s t 
                   r u n   o f   t h e   m e t h o d . 
 
           *   -   : l i t e r a l : ` \     X - A b s c i s s a   \   ` 
               -   T h e   n a m e   o f   t h e   u s e r   l a b e l   t h a t   h o l d s   t h e   d a t a 
                   r e p r e s e n t i n g   t h e   n e w   * X *   v a l u e s   o f   t h e   e v a l u a t i o n   r e s u l t . 
 
           *   -   : l i t e r a l : ` \     Y - A b s c i s s a   \   ` 
               -   S e e   : l i t e r a l : ` \     X - A b s c i s s a   \   ` .   I f   s e t   t o   * n o n e * ,   v a l u e s   i n   t h e 
                   r e s u l t   s h e e t   w i l l   b e   a s s i g n e d   * Y * ,   i f   s e t ,   v a l u e s 
                   w i l l   b e   a s s i g n e d   * Z *   ( e . g . ,   f o r   m a p   a n a l y s i s ) . 
 
           *   -   : l i t e r a l : ` \     X   S t a r t   V a l u e   \   ` 
               -   T h e   l o w e r   b o u n d   o f   * X *   v a l u e s   t o   e v a l u a t e ;   i f   * 0 * ,   w i l l 
                   d e f a u l t   t o   t h e   f i r s t   d a t a   r o w . 
 
           *   -   : l i t e r a l : ` \     X   S t o p   V a l u e   \   ` 
               -   T h e   u p p e r   b o u n d   o f   * X *   v a l u e s   t o   e v a l u a t e ;   i f   * 0 * ,   w i l l 
                   d e f a u l t   t o   t h e   l a s t   d a t a   r o w . 
 
 : u n d e r l i n e : ` M e t h o d s ` 
 " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 5   7 5 
           : h e a d e r - r o w s :   1 
 
           *   -   * * M e t h o d * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     P e a k   P o s i t i o n   \   ` 
               -   F i n d s   t h e   p o i n t   w i t h   t h e   h i g h e s t   * Y *   v a l u e   i n   t h e   g i v e n 
                   r a n g e . 
 
           *   -   : l i t e r a l : ` \     M a s s   C e n t r e   \   ` 
               -   C a l c u l a t e s   t h e   c e n t r o i d   i n   t h e   g i v e n   r a n g e . 
 
           *   -   : l i t e r a l : ` \     P e a k   I n t e n s i t y   \   ` 
               -   R e t u r n s   t h e   h i g h e s t   * Y *   v a l u e   i n   t h e   g i v e n   r a n g e . 
 
           *   -   : l i t e r a l : ` \     P e a k   A r e a   \   ` 
               -   S u m m a r i z e s   a l l   * Y *   v a l u e s   i n   t h e   g i v e n   r a n g e   ( p s e u d o - a r e a ) 
 
           *   -   : l i t e r a l : ` \     P e a k   F W H M   \   ` 
               -   C a l c u l a t e s   t h e   * f u l l   w i d t h   a t   h a l f   m a x i m u m *   b y   f i n d i n g   t h e 
                   * P e a k   P o s i t i o n *   * Y * \   m a x   i n   t h e   g i v e n   r a n g e   a n d   i t e r a t i n g   t o 
                   h i g h e r   a n d   l o w e r   * X *   v a l u e s   u n t i l   * Y *   | l t e q |   0 . 5   | t i m e s |   * Y * \   m a x   i n   b o t h 
                   d i r e c t i o n s . 
 
 m a p 
 ^ ^ ^ 
 
 T r a n s f o r m s   t h e   d a t a s e t s   i n   t h e   c u r r e n t l y   a c t i v e   w o r k s h e e t   t o   a   d i f f e r e n t 
 r e p r e s e n t a t i o n   ( e . g . ,   g e n e r a t e   * 3 D - M a p *   f r o m   * X Y Z *   c o l u m n s ) . 
 
 : u n d e r l i n e : ` P a r a m e t e r s ` 
 " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 0   8 0 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     M e t h o d   \   ` 
               -   D r o p d o w n   f i e l d   t o   s e l e c t   t h e   d a t a   c o n v e r s i o n   m e t h o d . 
 
 
 : u n d e r l i n e : ` M e t h o d s ` 
 " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   3 0   7 0 
           : h e a d e r - r o w s :   1 
 
           *   -   * * M e t h o d * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     X Y Z - D a t a   t o   M a t r i x   \   ` 
               -   T r a n s f o r m s   a   * Z *   d a t a s e t   i n t o   a n   * X Y Z * - M a p .   * X Y * 
                   d a t a   c a n   b e   e x t r a c t e d   f r o m   t h e   c o l u m n   d e s i g n a t i o n s   o r   f r o m   u s e r   i n p u t . 
 
           *   -   : l i t e r a l : ` \     4 D - L i n e s c a n   \   ` 
               -   E x t r a c t s   a   l i n e   s c a n   a l o n g   o n e   a x i s   f r o m   a n   i m p o r t e d 
                   X Y - | l a m b d a | - I   m a p   ( e . g . ,   f r o m   * N T - M D T *   o r   * L a b V i e w * ) . 
 
 i n t e r p o l a t e 
 ^ ^ ^ ^ ^ ^ ^ ^ ^ ^ ^ 
 
 I n t e r p o l a t e s   a l l   * X Y * - d a t a s e t s   i n   t h e   c u r r e n t l y   a c t i v e   w o r k s h e e t   o n t o   a 
 n e w   * X * - a x i s .   T h e   n e w   a x i s   m u s t   b e   i n c l u d e d   i n   t h e   s a m e   w o r k s h e e t . 
 
 : u n d e r l i n e : ` P a r a m e t e r s ` 
 " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 0   8 0 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     N e w   X - A x i s   \   ` 
               -   T h e   s o u r c e   c o l u m n   c o n t a i n i n g   t h e   n e w   * X * - a x i s   d a t a . 
 
 p e a k s 
 ^ ^ ^ ^ ^ 
 
 C o n v e n i e n c e   m e t h o d   f o r   p e a k   f i t t i n g   t h a t   c o l l e c t s   a   s e l e c t e d   c o l u m n   f r o m 
 a l l   * P e a k P r o p e r t i e s \ * *   w o r k s h e e t s   i n   t h e   c u r r e n t l y   a c t i v e   w o r k b o o k .   T h e 
 d a t a   a r e   c o l l e c t e d   i n   a   n e w   s h e e t ,   t r a n s p o s e d   a n d   s o m e   b a s i c   s t a t i s t i c s 
 ( m e a n   a n d   s t a n d a r d   d e v i a t i o n )   a r e   c a l c u l a t e d .   A l l   r e s u l t s   a r e 
 a u t o - u p d a t e d   s u c h   t h a t   a d j u s t m e n t s   t o   i n d i v i d u a l   f i t t i n g s   w i l l   d i r e c t l y 
 b e   r e f l e c t e d . 
 
 : u n d e r l i n e : ` P a r a m e t e r s ` 
 " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 5   7 5 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     N a m e   \   ` 
               -   T h e   d a t a s e t   i d e n t i f i e r   u s e d   t o   n a m e   t h e   r e s u l t   s h e e t s . 
 
           *   -   : l i t e r a l : ` \     T a r g e t   C o l u m n   \   ` 
               -   T h e   s o u r c e   c o l u m n   f r o m   t h e   * P e a k P r o p e r t i e s *   s h e e t . 
 
 s e t L o w e r B o u n d 
 ^ ^ ^ ^ ^ ^ ^ ^ ^ ^ ^ ^ ^ 
 
 R e p l a c e s   a l l   v a l u e s   i n   t h e   a c t i v e   w o r k s h e e t   s m a l l e r   t h a n   * l o w e r B o u n d * 
 w i t h   * 0 * . 
 
 * l o w e r B o u n d *   d e f a u l t s   t o   * 0 *   i f   o m i t t e d   ( a l l   n e g a t i v e   d a t a   a r e   s e t   t o   * 0 * ) . 
 
 : u n d e r l i n e : ` P a r a m e t e r s ` 
 " " " " " " " " " " " " " " " " " " " " " " " 
 
     . .   l i s t - t a b l e : : 
           : w i d t h s :   2 5   7 5 
           : h e a d e r - r o w s :   1 
 
           *   -   * * P a r a m e t e r * * 
               -   * * D e s c r i p t i o n * * 
 
           *   -   : l i t e r a l : ` \     l o w e r B o u n d   ( 0 )   \   ` 
               -   T h i s   p a r a m e t e r   m u s t   b e   p a s s e d   w h e n   c a l l i n g   t h e 
                   m e t h o d ,   t h e r e   i s   n o   u s e r   d i a l o g . 
 
 M i s c e l l a n e o u s 
 - - - - - - - - - - - - - 
 
 r e n a m e W b s 
 ^ ^ ^ ^ ^ ^ ^ ^ ^ 
 
 R e n a m e s   t h e   * S h o r t   N a m e *   f i e l d   o f   a l l   w o r k b o o k s   i n   t h e   c u r r e n t   f o l d e r 
 b a s e d   o n   t h e i r   * L o n g   N a m e s *   ( e . g . ,   t o   e n a b l e   s o r t i n g   i n   t h e   * H o r i b a 
 F l u o r e s s e n c e *   s o f t w a r e ) . 
 
 r e d u c e 
 ^ ^ ^ ^ ^ ^ 
 
 R e d u c e s   t h e   p r o j e c t ' s   C P U   l o a d   b y   d e l e t i n g   ( ! )   a l l   s p a r k l i n e s   i n   t h e 
 p r o j e c t   a n d   h i d i n g   a l l   w i n d o w s . 
 
 . .   # # # # # # # # # # # # # # # # # # # # # # # # #   D e f i n i t i o n s   # # # # # # # # # # # # # # # # # # # # # # # # #   . . 
 
 . .   s e c t n u m : : 
         : d e p t h :   3 
 
 . .   h e a d e r : : 
 
   
       . .   l i s t - t a b l e : : 
             : w i d t h :   1 0 0 % 
             : h e a d e r - r o w s :   0 
 
             *   -   . .   r s t - c l a s s : :   h e a d e r b o d y - s u p 
 
                     | t i t l e - s u p | 
 
                     . .   r s t - c l a s s : :   h e a d e r b o d y 
 
                     | t i t l e | 
 
 . .   f o o t e r : : 
 
   
       . .   l i s t - t a b l e : : 
             : w i d t h :   1 0 0 % 
             : w i d t h s :   8 0   2 0 
             : h e a d e r - r o w s :   0 
 
             *   -   . .   r s t - c l a s s : :   f o o t e r b o d y - l e f t 
 
                     | c o p y |   2 0 1 7 - 2 0 2 2   A l e x a n d e r   S c h m i t z - W u n d e r l i c h ,   U n i v e r s i t y   o f   D u i s b u r g - E s s e n 
 
                 -   . .   r s t - c l a s s : :   f o o t e r b o d y - r i g h t 
 
                     # # # P a g e # # #   o f   # # # T o t a l # # # 
 
 . .   | |           r e p l a c e : :   O r i g i n C   S p e c t r a l   A n a l y s i s 
 . .   | |     r e p l a c e : :   U s e r   G u i d e 
 
 . .   | t i t l e - s u p |     r e p l a c e : :   U s i n g 
 . .   | t i t l e |             r e p l a c e : :   S p e c t r a l   A n a l y s i s   w i t h   O r i g i n C 
 
 . .   | c o p y |       u n i c o d e : :   U + 0 0 0 A 9   . .   C O P Y R I G H T   S I G N 
 . .   | t i m e s |     u n i c o d e : :   U + 0 0 0 D 7   . .   M U L T I P L I C A T I O N   S I G N 
 . .   | l a m b d a |   u n i c o d e : :   U + 0 0 3 B B   . .   G R E E K   S M A L L   L A M B D A 
 . .   | l t e q |       u n i c o d e : :   U + 0 2 2 6 4   . .   L E S S   T H A N   O R   E Q U A L 