 . .   c s s c l a s s : :   t i t l e 
 
       | | | | 
 
 * * L a s t   U p d a t e : * *     0 7 . 0 3 . 2 0 2 2   ( v 1 . 2 . 2 ) 
 
 T h e   * O r i g i n C   S p e c t r a l   A n a l y s i s *   p a c k a g e   c a n   e a s i l y   b e   e x t e n d e d   i n 
 f u n c t i o n a l i t y   b y   i n s t a l l i n g   p l u g i n   p a c k a g e s   t o   * O r i g i n P r o * .   T h e   ` G i t H u b 
 r e p o s i t o r y   < h t t p s : / / g i t h u b . c o m / s f a d s c h m / O r i g i n C - S p e c t r a l - A n a l y s i s > ` _ _   o f 
 t h e   p r o j e c t   h o l d s   a n   e x e m p l a r y   p l u g i n   i n   t h e   * s r c *   d i r e c t o r y .   A   p a c k a g e d 
 v e r s i o n   i s   a l s o   p r o v i d e d   w i t h   t h e   r e l e a s e s   i n   t h e   * b u i l d *   d i r e c t o r y . 
 
 P l u g i n s   s h o u l d   b e   i n s t a l l a b l e   i n   t h e   s a m e   w a y   a s   t h e   m a i n   p a c k a g e .   I . e . , 
 t h e y   s h o u l d   b e   p r o v i d e d   a s   * O r i g i n P r o *   p a c k a g e s   i n   t h e   : l i t e r a l : ` \     . o p x   \   `   f o r m a t . 
 
 . .   c o n t e n t s : : 
       : d e p t h :   3 
 
 . .   r a w : :   p d f 
 
         P a g e B r e a k   d o c s P a g e 
 
 F i l e   S t r u c t u r e 
 = = = = = = = = = = = = = = 
 
 I n   p r i n c i p l e ,   t h e   f i l e   a n d   f o l d e r   s t r u c t u r e   o f   t h e   p l u g i n   p r o j e c t   i s   u p 
 t o   t h e   d e v e l o p e r   i f   a l l   r e f e r e n c e s   a r e   d e f i n e d   c o r r e c t l y .   F o r   p a c k a g i n g , 
 i t   i s   h o w e v e r   m o r e   t h a n   u s e f u l   t o   h a v e   a l l   s c r i p t   f i l e s   e n c l o s e d   i n   a 
 s i n g l e   p a r e n t   d i r e c t o r y   n a m e d   a s   t h e   p l u g i n   i t s e l f . 
 
 A s   a l l   s o u r c e   f i l e s   w i l l   b e   c o p i e d   t o   t h e   * U s e r   F i l e   F o l d e r *   d u r i n g 
 i n s t a l l ,   n o t   p r o v i d i n g   a   p a r e n t   d i r e c t o r y   w i l l   c r e a t e   a   m e s s   a n d   c a n 
 e s p a c i a l l y   l e a d   t o   p r o b l e m s   w i t h   a m b i g u o u s   : l i t e r a l : ` \     i n c l u d e   \   `   c a l l s . 
 
 R e f e r e n c i n g 
 = = = = = = = = = = = 
 
 W h e n   r e f e r e n c i n g   m e t h o d s   o r   f u n c t i o n s   o f   t h e   m a i n   p a c k a g e ,   t h e   r e l a t i v e 
 p a t h   f r o m   t h e   p l u g i n   d i r e c t o r y   m u s t   b e   g i v e n .   E . g . ,   i f   t h e   p l u g i n 
 r e s i d e s   i n   i t s   o w n   f o l d e r   * E x a m p l e   P l u g i n * ,   t h e   m a i n   p r o j e c t   c a n   b e 
 i n c l u d e d   l i k e   t h i s : : 
 
         # i n c l u d e   " . . \ S p e c t r a l   A n a l y s i s \ h e a d e r s \ l a n g . h " 
 
 B u i l d i n g 
 = = = = = = = = 
 
 A f t e r   c r e a t i n g   t h e   p l u g i n   f i l e s ,   t h e   p l u g i n   c a n   b e   p a c k a g e d   v i a   t h e 
 * O r i g i n P r o   P a c k a g e   M a n a g e r *   i n   t h e   * T o o l s *   m e n u .   P a y   a t t e n t i o n   t o 
 i n c l u d e   t h e   w h o l e   s o u r c e   f i l e   f o l d e r   a n d   n o t   o n l y   t h e   i n c l u d e d   f i l e s   t o 
 k e e p   t h e   f i l e   s t r u c t u r e   a l i v e .   T h e   * E x a m p l e   P l u g i n *   p a c k a g e   p r o v i d e d 
 w i t h   t h e   m a i n   p a c k a g e   c a n   b e   o p e n e d   a s   a   s t a r t i n g   p o i n t .   I n   t h e   * a f t e r 
 i n s t a l l a t i o n *   d i a l o g ,   t h e   i n s t a l l   s c r i p t   o f   t h e   p l u g i n   s h o u l d   b e 
 e x e c u t e d . 
 
 I n s t a l l a t i o n 
 = = = = = = = = = = = = 
 
 E a c h   p l u g i n   s h o u l d   b e   p r o v i d e d   w i t h   a n   i n s t a l l a t i o n   f i l e ,   e . g . , 
 : l i t e r a l : ` \     i n s t a l l . o g s   \   `   i n   t h e   * E x a m p l e   P l u g i n * .   T h i s   s c r i p t   w i l l   m a k e   t h e 
 p l u g i n   f u n c t i o n s   a v a i l a b l e   i n   t h e   * O r i g i n C *   w o r k s p a c e   a f t e r 
 i n s t a l l a t i o n . 
 
 I n   t h e   e x a m p l e   f i l e ,   t h e   p l u g i n   i s   s u p p o s e d   t o   b e   s t r u c t u r e d   l i k e   t h e 
 m a i n   p a c k a g e ,   w i t h   a   m a i n   s c r i p t   f i l e   i n   t h e   t o p - l e v e l   d i r e c t o r y   a n d 
 h e l p e r   f i l e s   i n   t h e   * h e a d e r s *   s u b - d i r e c t o r y .   F i r s t ,   a l l   o l d   f i l e s 
 c o n t a i n e d   i n   t h e   c u r r e n t   o r   p r e v i o u s   v e r s i o n   o f   t h e   p l u g i n   a r e   r e m o v e d 
 f r o m   t h e   * C o d e   B u i l d e r   W o r k s p a c e *   t o   p r e v e n t   d o u b l e   l o a d i n g   o f   f i l e s   a n d 
 c l a s s e s .   A f t e r w a r d s ,   a l l   f i l e s   c o n t a i n e d   i n   t h e   c u r r e n t   v e r s i o n   o f   t h e 
 p a c k a g e   a r e   r e f e r e n c e d   i n   t h e   * U s e r   A u t o l o a d *   f o l d e r   a n d   c o m p i l e d   a n d 
 l i n k e d .   T h i s   p r o c e d u r e   m a k e s   t h e   p l u g i n   m e t h o d s   a v a i l a b l e   a t   e v e r y   s t a r t 
 o f   a n   * O r i g i n P r o *   i n s t a n c e . 
 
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
 . .   | |     r e p l a c e : :   D e v e l o p e r   G u i d e 
 
 . .   | t i t l e - s u p |     r e p l a c e : :   E x t e n d i n g 
 . .   | t i t l e |             r e p l a c e : :   S p e c t r a l   A n a l y s i s   w i t h   O r i g i n C 
 
 . .   | c o p y |       u n i c o d e : :   U + 0 0 0 A 9   . .   C O P Y R I G H T   S I G N 