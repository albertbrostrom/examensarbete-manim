from manim import *
from manim_slides import Slide
from common.intro_text import IntroMixin
from common.style import *
from numpy import pi




class CompleteTheSquare(IntroMixin, Slide):
    def construct(self):
        # Play the intro
        self.next_slide()
        self.play_intro("$\mathbb{K}$vadratkomplettering")
        self.next_slide()
        intro_text = Tex('Låt oss börja med ett exempel')
        self.play(Create(intro_text))
        self.next_slide()
        ex = Tex('EX:',color=PURPLE_C)

        example_description = Tex('Kvadratkomplettera uttrycket')

        example = VGroup(ex,example_description).arrange(RIGHT)

        ex.shift(UP*0.04)

        x_squared = Tex('$x^2$')
        four_x = Tex('$4x$')
        constant_eight = Tex('$8$')

        plus_sign_1 = Tex(' + ')
        plus_sign_2 = Tex(' + ')

        original_expression  = VGroup(x_squared,plus_sign_1,four_x,plus_sign_2,constant_eight).arrange(RIGHT)

        expression_title = VGroup(example,original_expression).arrange(RIGHT).to_corner(UL)

        original_expression.shift(UP*0.08)

        self.play(Transform(intro_text,expression_title))

        self.next_slide()

        self.wait(2)

        x_squared_shape = Square(side_length=2)
        four_x_rectangle = Rectangle(width=2.5,
                         height=2)
        unit_squares = VGroup(
            *[Square(side_length=1.25/2,
                     color=ACCENT) for _ in range(8)]
        ).arrange_in_grid(
            rows=2,
            cols=4,
            buff=0.2
)
        main_shapes  = VGroup(x_squared_shape,four_x_rectangle,unit_squares).arrange(RIGHT,buff=1).shift(DOWN*0.5)

        upper_rectangle = Rectangle(width=1.25,
                         height=2,
                         color=SECONDARY)
        right_rectangle = Rectangle(width=1.25,
                         height=2,
                         color=SECONDARY)

        two_rectangles = VGroup(upper_rectangle,right_rectangle).arrange(RIGHT,buff=0.1).next_to(x_squared_shape,buff=1)

        # SQUARE ANIMATIONS
        self.play(x_squared.animate.set_color(color=PRIMARY))
        self.play(Create(x_squared_shape.set(color=PRIMARY)), run_time= 2)


        x_square_bottom_brace = Brace(x_squared_shape, DOWN,color=DARK_BLUE)
        x_square_left_brace = Brace(x_squared_shape, LEFT,color=DARK_BLUE)
        x_square_bottom_label = Tex("$x$",color=DARK_BLUE).next_to(x_square_bottom_brace, DOWN, buff=0.1)
        x_square_left_label = Tex("$x$",color=DARK_BLUE).next_to(x_square_left_brace, LEFT, buff=0.1)

        self.play(Create(x_square_bottom_brace),
                  Create(x_square_left_brace),
                  Create(x_square_left_label),
                  Create(x_square_bottom_label)
        )
        x_squared_label = x_squared.copy()
        self.add(x_squared_label)
        self.play(x_squared_label.animate.move_to(x_squared_shape.get_center()), run_time= 2)
        self.next_slide()
        # RECTANGLE ANIMATIONS
        self.play(four_x.animate.set_color(color=SECONDARY))
        self.play(Create(four_x_rectangle.set(color=SECONDARY)), run_time= 2)

        rectangle_height_brace = Brace(four_x_rectangle, DOWN,color=DARK_SECONDARY)
        rectangle_width_brace = Brace(four_x_rectangle, RIGHT,color=DARK_SECONDARY)
        rectangle_height_label = Tex("$4$",color=DARK_SECONDARY).next_to(rectangle_height_brace, DOWN, buff=0.1)
        rectangle_width_label = Tex("$x$",color=DARK_SECONDARY).next_to(rectangle_width_brace, RIGHT, buff=0.1)

        rectangle_bottom_center = four_x_rectangle.get_edge_center(DOWN)
        rectangle_top_center = four_x_rectangle.get_edge_center(UP)

        self.play(Create(rectangle_height_brace),
                          Create(rectangle_width_brace),
                          Create(rectangle_width_label),
                          Create(rectangle_height_label),
                          run_time= 2
                )

        four_x_label = four_x.copy()
        self.add(four_x_label)
        self.play(four_x_label.animate.move_to(four_x_rectangle.get_center()), run_time= 2)
        self.next_slide()
        upper_rectangle_label = Tex("$2x$",color=SECONDARY).move_to(upper_rectangle.get_center())
        right_rectangle_label = Tex("$2x$",color=SECONDARY).move_to(right_rectangle.get_center())

        rectangle_labels = VGroup(upper_rectangle_label,right_rectangle_label)

        rectangle_divider = DashedLine(rectangle_bottom_center,rectangle_top_center,color=DARK_SECONDARY)
        self.play(TransformMatchingShapes(four_x_label,rectangle_labels),Create(rectangle_divider), run_time= 2)
        self.remove(four_x_label)
        self.next_slide()
        upper_rectangle_brace = Brace(upper_rectangle,DOWN,color=DARK_SECONDARY)
        right_rectangle_brace = Brace(right_rectangle,DOWN,color=DARK_SECONDARY)
        upper_rectangle_brace_label = Tex("$2$",color=DARK_SECONDARY).next_to(upper_rectangle_brace, DOWN, buff=0.1)
        right_rectangle_brace_label = Tex("$2$",color=DARK_SECONDARY).next_to(right_rectangle_brace, DOWN, buff=0.1)

        self.wait(2)

        rectangle_braces = VGroup(upper_rectangle_brace,right_rectangle_brace)
        rectangle_brace_labels = VGroup(upper_rectangle_brace_label,right_rectangle_brace_label)

        self.play(TransformMatchingShapes(rectangle_height_brace,rectangle_braces),
                  TransformMatchingShapes(rectangle_height_label,rectangle_brace_labels),
                  FadeOut(rectangle_divider),
                  TransformMatchingShapes(four_x_rectangle,two_rectangles),
                  run_time=2
                  )
        self.wait(2)

        self.play(FadeOut(rectangle_width_brace),
                  FadeOut(rectangle_width_label),
                  run_time=2
                )
        self.next_slide()
        upper_rectangle.generate_target()
        upper_rectangle.target.rotate(pi/2)
        upper_rectangle.target.next_to(x_squared_shape,UP)

        upper_rectangle_label.generate_target()
        upper_rectangle_label.target.move_to(upper_rectangle.target.get_center())
        upper_rectangle_new_brace = Brace(upper_rectangle.target,LEFT,color=DARK_SECONDARY)
        upper_rectangle_new_brace_label = Tex('2',color=DARK_SECONDARY).next_to(upper_rectangle_new_brace,LEFT,buff=0.1)
        self.play(MoveToTarget(upper_rectangle),
                  MoveToTarget(upper_rectangle_label),
                  TransformMatchingShapes(upper_rectangle_brace,upper_rectangle_new_brace),
                  TransformMatchingShapes(upper_rectangle_brace_label,upper_rectangle_new_brace_label),
                  run_time=3
                  )
        self.next_slide()
        right_rectangle.generate_target()
        right_rectangle.target.next_to(x_squared_shape,RIGHT)
        right_rectangle_new_brace = Brace(right_rectangle.target,DOWN,color=DARK_SECONDARY)
        right_rectangle_new_brace_label = Tex('2',color=DARK_SECONDARY).next_to(right_rectangle_new_brace,DOWN,buff=0.1)
        self.play(MoveToTarget(right_rectangle),
                  right_rectangle_label.animate.move_to(right_rectangle.target.get_center()),
                  TransformMatchingShapes(right_rectangle_brace,right_rectangle_new_brace),
                  TransformMatchingShapes(right_rectangle_brace_label,right_rectangle_new_brace_label),
                  run_time=2
                  )
        self.next_slide()
        # SQUARES ANIMATION
        missing_square_outline = DashedVMobject(Square(1.25,color=ACCENT)).next_to(upper_rectangle,RIGHT)
        self.play(Create(missing_square_outline), run_time= 2)
        left_unit_square_pair = unit_squares[:2]#.set_color(color=SECONDARY)
        right_unit_square_pair = unit_squares[4:6]#.set_color(color=SECONDARY)
        missing_square = Square(1.25,color=ACCENT).next_to(unit_squares,LEFT,buff=-1)
        
        self.next_slide()
        
        missing_square_top_brace = Brace(missing_square_outline,UP,color=DARK_ACCENT)
        missing_square_right_brace = Brace(missing_square_outline,RIGHT, color=DARK_ACCENT)

        missing_square_top_label = Tex('2',color=DARK_ACCENT).next_to(missing_square_top_brace,UP,buff=0.1)
        missing_square_right_label = Tex('2',color=DARK_ACCENT).next_to(missing_square_right_brace,RIGHT,buff=0.1)
        self.play(Create(missing_square_right_brace),
                  Create(missing_square_top_brace),
                  Create(missing_square_right_label),
                  Create(missing_square_top_label),
                  run_time= 2
                  )
        self.next_slide()
        self.play(constant_eight.animate.set_color(ACCENT))
        
        self.play(Create(unit_squares))
        self.next_slide()
        unit_square_labels = VGroup(
            *[Tex('1',color=ACCENT).move_to(unit_squares[i].get_center()) for i in range(8)]
        )

        self.play(TransformMatchingShapes(constant_eight.copy(),unit_square_labels), run_time= 2)
        self.next_slide()
        unit_square_pairs = VGroup(left_unit_square_pair,right_unit_square_pair)
        unit_square_pair_labels = VGroup(unit_square_labels[:2],unit_square_labels[4:6])
        missing_square_label = Tex('4',color=ACCENT).move_to(missing_square.get_center())
        self.play(TransformMatchingShapes(unit_square_pairs,missing_square),
                  TransformMatchingShapes(unit_square_pair_labels,missing_square_label),
                  run_time= 2
                  )
        self.next_slide()
        missing_square.generate_target()
        missing_square.target.next_to(upper_rectangle,RIGHT)
        self.play(MoveToTarget(missing_square),missing_square_label.animate.move_to(missing_square.target.get_center()), run_time= 2)
        self.next_slide()
        self.play(FadeOut(missing_square_top_label),
                  FadeOut(missing_square_right_label),
                  FadeOut(missing_square_top_brace),
                  FadeOut(missing_square_right_brace),
                  FadeOut(missing_square_outline),
                  run_time= 2
                  )
        
        upper_rectangle_group = VGroup(upper_rectangle,upper_rectangle_new_brace,upper_rectangle_new_brace_label,upper_rectangle_label)
        right_rectangle_group = VGroup(right_rectangle,right_rectangle_new_brace,right_rectangle_new_brace_label,right_rectangle_label)
        missing_square_group = VGroup(missing_square,missing_square_label)

        self.play(upper_rectangle_group.animate.shift(DOWN*0.25), run_time= 1.5)
        self.play(right_rectangle_group.animate.shift(LEFT*0.25), run_time= 1.5)
        self.play(missing_square_group.animate.shift(DOWN*0.25,LEFT*0.25), run_time= 1.5)
        self.next_slide()
        completed_square_outline = SurroundingRectangle(
            VGroup(x_squared_shape,
                   upper_rectangle,
                   right_rectangle,
                   missing_square),
                   buff=0,color=DARK_DANGER)

        left_dimension_group = VGroup(upper_rectangle_new_brace,upper_rectangle_new_brace_label,x_square_left_brace,x_square_left_label)
        bottom_dimension_group = VGroup(right_rectangle_new_brace,right_rectangle_new_brace_label,x_square_bottom_label,x_square_bottom_brace)

        completed_left_brace = Brace(completed_square_outline,LEFT,color=DARK_DANGER)
        completed_left_label = Tex(r'$x+2$',color=DARK_DANGER).next_to(completed_left_brace,LEFT,buff=0.1)

        completed_left_dimension_group = VGroup(completed_left_brace,completed_left_label)

        completed_bottom_brace = Brace(completed_square_outline,DOWN,color=DARK_DANGER)
        completed_bottom_label = Tex(r'$x+2$',color=DARK_DANGER).next_to(completed_bottom_brace,DOWN,buff=0.1)

        completed_bottom_dimension_group = VGroup(completed_bottom_brace,completed_bottom_label)

        self.play(TransformMatchingShapes(left_dimension_group,completed_left_dimension_group),
                  TransformMatchingShapes(bottom_dimension_group,completed_bottom_dimension_group), run_time= 2)
        upper_rectangle_group.remove(upper_rectangle_new_brace,upper_rectangle_new_brace_label)
        right_rectangle_group.remove(right_rectangle_new_brace,right_rectangle_new_brace_label)

        self.play(Create(completed_square_outline),
                  FadeOut(x_squared_label),
                  FadeOut(upper_rectangle_group),
                  FadeOut(right_rectangle_group),
                  FadeOut(missing_square_group),
                  FadeOut(x_squared_shape),
                  run_time= 3)
        self.next_slide()
        factor_labels = VGroup(completed_bottom_label.copy(),
                           completed_left_label.copy())

        completed_square_expression = Tex(r'$(x+2)(x+2)$',color=DARK_DANGER).move_to(completed_square_outline.get_center())

        self.play(TransformMatchingShapes(factor_labels,completed_square_expression), run_time= 1.5)
        self.next_slide()
        self.play(Transform(completed_square_expression,Tex(r'$(x+2)^2$',color=DARK_DANGER).move_to(completed_square_outline.get_center())), run_time= 2)
        self.next_slide()
        self.play(FadeOut(completed_left_dimension_group),
                  FadeOut(completed_bottom_dimension_group),
                  run_time= 2)
        self.next_slide()
        remaining_unit_square_pair_1 = unit_squares[2:4]
        remaining_unit_square_pair_2 = unit_squares[6:8]
        remaining_labels_1 = unit_square_labels[2:4]
        remaining_labels_2 = unit_square_labels[6:8]
        remaining_unit_square_labels = VGroup(remaining_labels_1,remaining_labels_2)
        remaining_unit_squares = VGroup(remaining_unit_square_pair_1,remaining_unit_square_pair_2,remaining_unit_square_labels)

        self.play(remaining_unit_squares.animate.next_to(completed_square_outline,RIGHT,buff=1),run_time=2)

        four = Tex(r'$4$',color=ACCENT).next_to(remaining_unit_squares,UP,buff=0.25)
        self.play(TransformMatchingShapes(remaining_unit_square_labels,four),run_time=2)

        self.next_slide()

        final_x_squared = Tex('$x^2$')
        final_four_x = Tex('$4x$')
        final_constant = Tex('$8$')
        final_plus_1 = Tex(' + ')
        final_plus_2 = Tex(' + ')

        final_expression = VGroup(final_x_squared,final_plus_1,final_four_x,final_plus_2,final_constant).arrange(RIGHT).next_to(original_expression,DOWN,buff = 1.5).shift(RIGHT*0.5)
        equals_sign = Tex('=').next_to(final_expression,DOWN,buff=0.5)
        self.play(Create(final_expression),Create(equals_sign))
        self.next_slide()
        self.play(completed_square_expression.animate.next_to(equals_sign,DOWN,buff=0.5).shift(LEFT*0.75))
        self.play(Create(Tex(' + ').next_to(equals_sign,DOWN,buff=0.6).shift(RIGHT*0.4)))

        self.next_slide()

        self.play(four.animate.next_to(equals_sign,DOWN,buff = 0.6).shift(RIGHT*0.9), run_time=2)
        self.next_slide()
        self.play(FadeIn(x_squared_shape),
                  FadeIn(x_squared_label),
                  final_x_squared.animate.set_color(color=PRIMARY),
                  run_time= 2)
        self.next_slide()
        self.play(FadeOut(x_squared_shape),
                  FadeOut(x_squared_label),
                  final_x_squared.animate.set_color(color=BLACK),
                  run_time= 2)
        self.next_slide()
        self.play(FadeIn(upper_rectangle_group),
                  FadeIn(right_rectangle_group),
                  final_four_x.animate.set_color(color=SECONDARY),
                  run_time= 2)
        self.next_slide()
        self.play(FadeOut(upper_rectangle_group),
                  FadeOut(right_rectangle_group),
                  final_four_x.animate.set_color(color=BLACK),
                  run_time= 2)
        self.next_slide()
        self.play(FadeIn(missing_square_group),
                  FadeIn(remaining_unit_square_labels),
                  final_constant.animate.set_color(color=ACCENT),
                    run_time= 2)
        self.next_slide()
        self.play(FadeOut(missing_square_group),
                  FadeOut(remaining_unit_square_labels),
                  final_constant.animate.set_color(color=BLACK),
                    run_time= 2)
        self.next_slide()
        #self.interactive_embed()

        self.wait(2)
